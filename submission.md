# Project 5 Submission — Mixtape Bug Hunt

## Milestone 1: Codebase Map

### Main Files

**app.py**
Flask application factory. Defines the `db = SQLAlchemy()` instance at module level (which is why `python app.py` causes a double-import error — models import `db` from here, so running `app.py` directly re-executes that import outside the factory context). Registers four blueprints with URL prefixes: `/songs`, `/playlists`, `/users`, `/feed`. Creates all DB tables inside `create_app()` via `db.create_all()`.

**models.py**
Defines 6 SQLAlchemy models and 3 association tables:

| Model | Key fields | Notes |
|---|---|---|
| `User` | `listening_streak`, `last_listened_at` | Self-referential many-to-many via `friendships` table |
| `Song` | `title`, `artist`, `shared_by` (FK → User) | Many-to-many with `Tag` via `song_tags` |
| `Tag` | `name` | Pure lookup table |
| `ListeningEvent` | `user_id`, `song_id`, `listened_at` | One row per play |
| `Rating` | `user_id`, `song_id`, `score` (1–5) | Unique constraint on (user_id, song_id) — one rating per user per song |
| `Playlist` | `created_by`, `is_collaborative` | Songs linked via `playlist_entries` |
| `Notification` | `notification_type`, `body`, `read` | Created by service layer, not routes |

`playlist_entries` is the most complex association table — it adds `position` (explicit ordering), `added_by`, and `added_at` columns beyond the basic join.

**routes/ (4 files)**
Each file is a Flask Blueprint. Routes do only three things: parse request input, call a service function, and format the JSON response. Zero business logic lives here.

**services/ (5 files)**
All business logic. Each service maps to one domain:

| Service | Responsibility |
|---|---|
| `streak_service.py` | Records listening events, updates `listening_streak` and `last_listened_at` on User |
| `feed_service.py` | Queries recent `ListeningEvent` rows for a user's friends |
| `search_service.py` | Queries `Song` by title/artist with a `LIKE` filter |
| `notification_service.py` | Creates `Notification` rows; also owns `add_to_playlist` and `rate_song` because those actions trigger notifications |
| `playlist_service.py` | Creates playlists and queries their songs ordered by `position` |

---

### Data Flow: User Rates a Song

1. Client sends `POST /songs/<song_id>/rate` with `{ "user_id": "...", "score": 4 }`
2. `routes/songs.py` → `rate()` parses `user_id` and `score`, calls `notification_service.rate_song(user_id, song_id, score)`
3. `notification_service.rate_song()`:
   - Validates score is 1–5
   - Fetches `Song` and `User` from DB
   - Upserts a `Rating` row (updates score if one already exists for this user+song pair)
   - Commits
   - *(Bug #4: should also call `create_notification()` for the song's sharer here, but doesn't)*
4. Returns the `Rating` dict with 201

### Data Flow: View Playlist Songs

1. Client sends `GET /playlists/<playlist_id>/songs`
2. `routes/playlists.py` → `get_songs()` calls `playlist_service.get_playlist_songs(playlist_id)`
3. `playlist_service.get_playlist_songs()`:
   - Fetches `Playlist` by ID
   - Joins `Song` → `playlist_entries` filtered by `playlist_id`, ordered by `position` ASC
   - *(Bug #5: returns `songs[:-1]`, silently dropping the last song)*
4. Returns list of song dicts

---

### Patterns I Noticed

- **Strict route/service separation.** Every route is 5–10 lines. All decisions happen in services.
- **`notification_service` owns more than notifications.** `add_to_playlist` and `rate_song` live there because those are the two actions that trigger notifications — it's the natural place to ensure the side effect never gets skipped.
- **Association tables are used directly with `db.session.execute()`** in `seed_data.py` for inserts, but queried via SQLAlchemy relationships or explicit joins in services. This means bugs in join queries (like missing `.distinct()`) won't be caught by the ORM.
- **All IDs are UUID strings**, not integers. Nothing auto-increments.
- **Friendships are not symmetric by default** — `seed_data.py` inserts both directions manually. The `friends` relationship only follows `user_id → friend_id`, so if only one direction is inserted, the friendship is invisible from one side.

---

## Milestone 2: Bug Fixes

### Bug 1 — Streak resets every Sunday (`streak_service.py`)

**Root cause:** `update_listening_streak()` had the condition `days_since_last == 1 and today.weekday() != 6`. `weekday() == 6` is Sunday, so any listen on a Sunday after listening on Saturday would fall through to the `else` branch and reset the streak to 1 instead of incrementing it.

**Fix:** Removed `and today.weekday() != 6`.

```python
# Before
elif days_since_last == 1 and today.weekday() != 6:
# After
elif days_since_last == 1:
```

---

### Bug 2 — Friends Listening Now shows people from yesterday (`feed_service.py`)

**Root cause:** `RECENT_THRESHOLD = timedelta(hours=24)` — a 24-hour window is not "listening now", it's "listened today or yesterday". Any event from up to 24 hours ago would appear.

**Fix:** Changed threshold to 30 minutes.

```python
# Before
RECENT_THRESHOLD = timedelta(hours=24)
# After
RECENT_THRESHOLD = timedelta(minutes=30)
```

---

### Bug 3 — Same song appears twice in search (`search_service.py`)

**Root cause:** `search_songs()` does an `outerjoin` on `song_tags` to enable tag-based filtering, but then returns all rows. A song with 3 tags produces 3 joined rows, so it appears 3 times in results.

**Fix:** Added `.distinct()` before `.all()`.

```python
.distinct()
.all()
```

---

### Bug 4 — No notification when a friend rates your song (`notification_service.py`)

**Root cause:** `rate_song()` saved the `Rating` and committed, but never called `create_notification()`. The `add_to_playlist` function right above it does call `create_notification()` — the pattern was there, just not applied to ratings.

**Fix:** Added a `create_notification()` call after commit, guarded by `song.shared_by != user_id` (don't notify yourself).

```python
if song.shared_by != user_id:
    create_notification(
        user_id=song.shared_by,
        notification_type="song_rated",
        body=f"{rater.username} rated your song '{song.title}' {score}/5.",
    )
```

---

### Bug 5 — Last song in a playlist never shows up (`playlist_service.py`)

**Root cause:** `get_playlist_songs()` returned `songs[:-1]` — Python slice that drops the last element. Every playlist was silently missing its final song.

**Fix:** Changed to `songs`.

```python
# Before
return [song.to_dict() for song in songs[:-1]]
# After
return [song.to_dict() for song in songs]
```
