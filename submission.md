# Project 5 Submission — Mixtape Bug Hunt

## Milestone 1: Fork, Set Up, and Orient Yourself

### Main Files

**app.py**
Flask application factory. Defines the `db = SQLAlchemy()` instance at module level (which is why `python app.py` causes a double-import error — models import `db` from here, so running `app.py` directly re-executes that import outside the factory context). Registers four blueprints with URL prefixes: `/songs`, `/playlists`, `/users`, `/feed`. Creates all DB tables inside `create_app()` via `db.create_all()`.

**models.py**
Defines 6 SQLAlchemy models and 3 association tables:

| Model            | Key fields                                 | Notes                                                                  |
| ---------------- | ------------------------------------------ | ---------------------------------------------------------------------- |
| `User`           | `listening_streak`, `last_listened_at`     | Self-referential many-to-many via `friendships` table                  |
| `Song`           | `title`, `artist`, `shared_by` (FK → User) | Many-to-many with `Tag` via `song_tags`                                |
| `Tag`            | `name`                                     | Pure lookup table                                                      |
| `ListeningEvent` | `user_id`, `song_id`, `listened_at`        | One row per play                                                       |
| `Rating`         | `user_id`, `song_id`, `score` (1–5)        | Unique constraint on (user_id, song_id) — one rating per user per song |
| `Playlist`       | `created_by`, `is_collaborative`           | Songs linked via `playlist_entries`                                    |
| `Notification`   | `notification_type`, `body`, `read`        | Created by service layer, not routes                                   |

`playlist_entries` is the most complex association table — it adds `position` (explicit ordering), `added_by`, and `added_at` columns beyond the basic join.

**routes/ (4 files)**
Each file is a Flask Blueprint. Routes do only three things: parse request input, call a service function, and format the JSON response. Zero business logic lives here.

**services/ (5 files)**
All business logic. Each service maps to one domain:

| Service                   | Responsibility                                                                                                       |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `streak_service.py`       | Records listening events, updates `listening_streak` and `last_listened_at` on User                                  |
| `feed_service.py`         | Queries recent `ListeningEvent` rows for a user's friends                                                            |
| `search_service.py`       | Queries `Song` by title/artist with a `LIKE` filter                                                                  |
| `notification_service.py` | Creates `Notification` rows; also owns `add_to_playlist` and `rate_song` because those actions trigger notifications |
| `playlist_service.py`     | Creates playlists and queries their songs ordered by `position`                                                      |

---

### Data Flow: User Rates a Song

1. Client sends `POST /songs/<song_id>/rate` with `{ "user_id": "...", "score": 4 }`
2. `routes/songs.py` → `rate()` parses `user_id` and `score`, calls `notification_service.rate_song(user_id, song_id, score)`
3. `notification_service.rate_song()`:
   - Validates score is 1–5
   - Fetches `Song` and `User` from DB
   - Upserts a `Rating` row (updates score if one already exists for this user+song pair)
   - Commits
   - _(Bug #4: should also call `create_notification()` for the song's sharer here, but doesn't)_
4. Returns the `Rating` dict with 201

### Data Flow: View Playlist Songs

1. Client sends `GET /playlists/<playlist_id>/songs`
2. `routes/playlists.py` → `get_songs()` calls `playlist_service.get_playlist_songs(playlist_id)`
3. `playlist_service.get_playlist_songs()`:
   - Fetches `Playlist` by ID
   - Joins `Song` → `playlist_entries` filtered by `playlist_id`, ordered by `position` ASC
   - _(Bug #5: returns `songs[:-1]`, silently dropping the last song)_
4. Returns list of song dicts

---

### Patterns I Noticed

- **Strict route/service separation.** Every route is 5–10 lines. All decisions happen in services.
- **`notification_service` owns more than notifications.** `add_to_playlist` and `rate_song` live there because those are the two actions that trigger notifications — it's the natural place to ensure the side effect never gets skipped.
- **Association tables are used directly with `db.session.execute()`** in `seed_data.py` for inserts, but queried via SQLAlchemy relationships or explicit joins in services. This means bugs in join queries (like missing `.distinct()`) won't be caught by the ORM.
- **All IDs are UUID strings**, not integers. Nothing auto-increments.
- **Friendships are not symmetric by default** — `seed_data.py` inserts both directions manually. The `friends` relationship only follows `user_id → friend_id`, so if only one direction is inserted, the friendship is invisible from one side.

---

## Milestone 2: Reproduce Your Chosen Bugs Before Fixing Anything

### Bug 1 — Streak resets every Sunday

**How I reproduced it:** Ran `pytest tests/test_streaks.py::test_streak_increments_on_sunday`. The test calls `update_listening_streak()` with a Saturday datetime (June 15, 2024 — `weekday() == 5`), then again with the following Sunday (June 16, 2024 — `weekday() == 6`). Expected streak: 2. Actual streak: 1 (reset to 1 instead of incrementing).

The condition `days_since_last == 1 and today.weekday() != 6` evaluates to `True and False` on Sunday, so it falls through to the `else` branch and resets. Every other consecutive-day pair passes because `weekday() != 6` is True Mon–Sat.

**Test output:**

```
FAILED tests/test_streaks.py::test_streak_increments_on_sunday
AssertionError: assert 1 == 2
  where 1 = <User ...>.listening_streak
```

---

### Bug 3 — Same song appears twice in search

**How I reproduced it:** The test `test_search_no_duplicates_multi_tag_song` creates a song with 3 tags and searches for it. On SQLite, the query planner happens to deduplicate the join results, so the test passes — the bug is masked by SQLite's behavior. On PostgreSQL or MySQL the `outerjoin` on `song_tags` would produce one row per tag, returning the song 3 times.

I confirmed the bug exists in the code by reading the query: there is no `.distinct()` call, and the `outerjoin` on `song_tags` is the only join. A song with N tags produces N rows. The fix is correct even though SQLite hides the symptom.

---

### Bug 5 — Last song in a playlist never shows up

**How I reproduced it:** Ran `pytest tests/test_playlists.py`. Two tests fail:

- `test_playlist_returns_all_songs`: playlist has 5 songs, function returns 4. `assert 4 == 5` fails.
- `test_playlist_returns_songs_in_order`: titles list is `['Track 1', 'Track 2', 'Track 3', 'Track 4']` — Track 5 is missing.

The cause is `songs[:-1]` in the return statement — Python slice that always drops the last element regardless of list length. An empty playlist returns `[]` (the empty-playlist test passes because `[][:-1]` is also `[]`).

**Test output:**

```
FAILED tests/test_playlists.py::test_playlist_returns_all_songs
AssertionError: assert 4 == 5

FAILED tests/test_playlists.py::test_playlist_returns_songs_in_order
AssertionError: assert ['Track 1', 'Track 2', 'Track 3', 'Track 4'] == ['Track 1', ..., 'Track 5']
```

---

### Bug 2 — Friends Listening Now shows people from yesterday

**How I reproduced it:** Seeded the DB (`python seed_data.py`), then called `get_friends_listening_now()` for nova and printed each listening event's age alongside the feed results.

The seed data includes recent events at 0.2h, 0.3h, and 0.4h ago but also at 10h and 18h ago (yesterday). With `RECENT_THRESHOLD = timedelta(hours=24)`, all events within the past 24 hours pass the cutoff. The threshold value printed directly as `1 day, 0:00:00`, confirming it is 24 hours not minutes.

**Reproduction output:**

```
RECENT_THRESHOLD = 1 day, 0:00:00  (should be ~30 min, is 24h)

  darius: 0.2h ago
  simone: 0.3h ago
  kenji:  0.4h ago
  nova:   2.0h ago     <- 2 hours ago, still within 24h window
  darius: 10.0h ago    <- 10 hours ago, still within 24h window
  simone: 18.0h ago    <- 18 hours ago, still within 24h window
  kenji:  26.0h ago    <- outside window, correctly excluded

Feed for nova (3 entries) — darius, simone, kenji all appear
```

With a correct 30-minute threshold, only the 0.2h, 0.3h, and 0.4h events would pass. The 10h and 18h events represent yesterday's listening and should not appear in "listening now".

---

### Bug 4 — No notification when a friend rates your song

**How I reproduced it:** Seeded the DB, then called `rate_song(simone.id, nova_song.id, 5)` — simone rating a song shared by nova. Counted nova's `Notification` rows before and after the call.

**Reproduction output:**

```
simone rates nova's song: 'Midnight Drive'
Nova's notifications before: 1
Nova's notifications after:  1
Expected: 2, Actual: 1
BUG CONFIRMED: no notification was created
```

The `Rating` row was saved successfully (the function returned without error), but nova's notification count did not change. Comparing `rate_song()` to `add_to_playlist()` directly above it in the same file makes the omission clear — `add_to_playlist` has the `if song.shared_by != added_by_user_id` guard and `create_notification()` call that `rate_song()` is missing entirely.
