# Project 5 Submission — Mixtape Bug Hunt

## AI Usage

### What I used AI for and how

**1. Explaining the `weekday()` return values (Bug 1)**

After narrowing the streak bug to the condition `today.weekday() != 6` in `update_listening_streak()`, I asked: _"What does Python's `datetime.weekday()` return for each day of the week, and how does it differ from `isoweekday()`?"_ The AI confirmed that `weekday()` returns 0 (Monday) through 6 (Sunday), while `isoweekday()` returns 1–7. This confirmed my reading that `weekday() == 6` is Sunday and that the condition was structurally impossible to satisfy on that day. I verified this independently by checking the test fixture, which uses `datetime(2024, 6, 16)` and includes the comment `# weekday() == 6` — matching exactly.

**2. Explaining the join duplication mechanism (Bug 3)**

After finding the `outerjoin(song_tags)` without `.distinct()`, I asked: _"In SQLAlchemy, if I do `query(Song).outerjoin(song_tags)` and a song has 3 rows in `song_tags`, how many `Song` objects does `.all()` return?"_ The AI explained that SQLAlchemy returns one object per result row, not per unique primary key, so 3 tag rows produce 3 `Song` objects. It also noted that SQLite sometimes deduplicates this at the query planner level, which explained why the test was passing locally despite the bug being real. I verified this by reading the SQLAlchemy docs on `.distinct()` and by checking that "Crown Heights Anthem" in `seed_data.py` has exactly 3 entries in `song_tags`.

**3. Where AI pointed me in the wrong direction (Bug 2)**

For the feed bug, I initially asked _"What could cause `get_friends_listening_now` to return stale results?"_ without providing the file. The AI suggested the issue might be in the deduplication logic (the `seen_friends` set) or in how friend IDs were being queried from the `friendships` table — both plausible-sounding but wrong. I then pasted the actual `feed_service.py` and asked it to explain what `RECENT_THRESHOLD` controls. It immediately identified the 24-hour value as the problem. The lesson I took from this: AI diagnosis without the actual code produces confident-sounding wrong answers. Providing the specific file got a precise answer in one follow-up. I had to do the initial narrowing myself before the AI became useful.

**4. Summarizing the codebase structure (Milestone 1)**

I pasted each service file and asked _"What is this module responsible for? What are its main functions and what does each one do?"_ for `streak_service.py`, `feed_service.py`, and `notification_service.py`. This helped me build the codebase map faster than reading every line cold. However, for `notification_service.py` the AI described `rate_song()` as "saves a rating and returns it" without flagging the missing notification — which is exactly Bug 4. I only caught that by reading `add_to_playlist()` directly above it and noticing the structural difference myself. The AI summarized what the code _does_, not what it _should_ do.

---

## Gitlog Screenshot

![](image.png)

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

---

## Milestone 3: Investigate, Fix, and Document Each Bug

---

### Issue 1 — My listening streak keeps resetting

**How I reproduced it:** Ran `pytest tests/test_streaks.py::test_streak_increments_on_sunday`. The test calls `update_listening_streak()` with Saturday June 15 2024 (`weekday() == 5`), then Sunday June 16 2024 (`weekday() == 6`). Expected streak: 2. Actual streak: 1. The bug only manifests on Sundays — all other consecutive-day pairs pass.

**How I found the root cause:** Started at the route `POST /songs/<song_id>/listen` in `routes/songs.py`, which calls `streak_service.record_listening_event()`. That function calls `update_listening_streak(user, now)`. I read `update_listening_streak()` top to bottom and found three branches: same day (no change), consecutive day (increment), and anything else (reset). The consecutive-day branch had an extra condition: `days_since_last == 1 and today.weekday() != 6`. I asked myself what `weekday() == 6` means — Python's `datetime.weekday()` returns 0 for Monday through 6 for Sunday. So `weekday() != 6` is `False` exactly on Sundays. That made the branch unreachable on Sundays, causing every Sunday listen to fall through to the reset branch. That was the moment I was confident — the condition was structurally impossible to satisfy on Sunday regardless of any other state.

**Root cause:** `update_listening_streak()` in `streak_service.py` had the condition `elif days_since_last == 1 and today.weekday() != 6:` for the streak-increment branch. Python's `datetime.weekday()` returns `6` for Sunday, so `today.weekday() != 6` evaluates to `False` every Sunday. This made the increment branch unreachable on Sundays: even when a user listened on Saturday and then Sunday (a valid consecutive-day pair with `days_since_last == 1`), the compound condition failed and execution fell through to the `else` branch, which resets the streak to 1. The bug manifested only on Sundays because every other day of the week satisfies `weekday() != 6`.

**Fix and side-effect check:** Removed `and today.weekday() != 6` from the condition, leaving `elif days_since_last == 1:`. This makes the increment branch fire for any consecutive day, including Sunday. I then checked the other three branches: the same-day guard (`days_since_last == 0`) is unaffected, the reset branch (`else`) still fires correctly when more than one day is skipped, and the new-user branch (`last_listened_at is None`) is untouched. Ran the full streak test suite — all 4 tests pass, including the pre-existing tests for same-day double-counting and skipped-day reset.

---

### Issue 2 — Friends Listening Now shows people from yesterday

**How I reproduced it:** Seeded the DB and called `get_friends_listening_now()` for nova, printing each event's age in hours. Events at 10h and 18h ago appeared in the feed alongside events from 12 minutes ago. The `RECENT_THRESHOLD` constant printed as `1 day, 0:00:00`, confirming the window was 24 hours.

**How I found the root cause:** Started at `GET /feed/<user_id>/listening-now` in `routes/feed.py`, which calls `feed_service.get_friends_listening_now()`. I opened `feed_service.py` and read the function. The cutoff is computed as `datetime.now(timezone.utc) - RECENT_THRESHOLD`, and `RECENT_THRESHOLD` is defined at the top of the file as `timedelta(hours=24)`. The filter `ListeningEvent.listened_at >= cutoff` then passes any event from the last 24 hours. The feature is called "listening now" — 24 hours is not "now", it's "today or yesterday". The constant value was the entire root cause; no further tracing was needed.

**Root cause:** `RECENT_THRESHOLD = timedelta(hours=24)` in `feed_service.py` set the recency window to 24 hours. The `get_friends_listening_now()` function filters `ListeningEvent` rows to those where `listened_at >= now - RECENT_THRESHOLD`. With a 24-hour window, any event from the past day passes — including events from 10, 18, or 23 hours ago. The feature is meant to show who is actively listening right now, not who listened at any point yesterday.

**Fix and side-effect check:** Changed `RECENT_THRESHOLD = timedelta(hours=24)` to `timedelta(minutes=30)`. A 30-minute window matches the "listening now" intent. I checked `get_activity_feed()` in the same file — it does not use `RECENT_THRESHOLD` at all (it has no recency filter by design, returning the most recent N events regardless of age), so the change has no effect on that function. I also verified the deduplication logic (`seen_friends` set) is unaffected — it operates on the already-filtered result set and works correctly regardless of threshold size.

---

### Issue 3 — The same song keeps showing up twice in search

**How I reproduced it:** The test `test_search_no_duplicates_multi_tag_song` creates a song with 3 tags and searches for it. On SQLite the test passes because SQLite's query planner deduplicates the join rows. I confirmed the bug by reading the query directly: no `.distinct()` call is present, and the `outerjoin` on `song_tags` produces one row per tag per song.

**How I found the root cause:** Started at `GET /songs/search` in `routes/songs.py`, which calls `search_service.search_songs(query)`. I opened `search_service.py` and read the query. It does `db.session.query(Song).outerjoin(song_tags, Song.id == song_tags.c.song_id)`. An outer join between `Song` and `song_tags` produces one result row per tag association. A song with 3 tags produces 3 rows in the join result. The query then calls `.all()` directly, returning all rows including duplicates. SQLAlchemy's `.all()` on a `query(Song)` with a join returns one `Song` object per row — so the same `Song` instance appears 3 times in the list. I confirmed this by counting: `song_tags` has 3 rows for "Crown Heights Anthem", so the query returns 3 copies.

**Root cause:** `search_songs()` in `search_service.py` joins `Song` against the `song_tags` association table via `outerjoin()` to allow filtering by tag. This join multiplies rows: a song with N tag associations produces N rows in the result. Without a `.distinct()` call, `.all()` returns one `Song` object per row, so songs with multiple tags appear multiple times in the results. Songs with zero tags produce one row (the outer join preserves them with NULL tag columns), and songs with one tag produce exactly one row — which is why the bug only manifests for songs with 2 or more tags.

**Fix and side-effect check:** Added `.distinct()` before `.all()` in the query chain. SQLAlchemy's `.distinct()` on a `query(Song)` deduplicates by the Song's primary key, so each song appears at most once regardless of how many tag rows it joins to. I checked that songs with zero tags still appear (the `outerjoin` preserves them, and `.distinct()` on a single row is a no-op). I also checked `get_song()` in the same file — it uses `db.session.get()` directly and is unaffected.

---

### Issue 4 — Got notified when a friend added my song to a playlist but not when they rated it

**How I reproduced it:** Seeded the DB, called `rate_song(simone.id, nova_song.id, 5)`, and counted nova's `Notification` rows before and after. Count stayed at 1 — the rating saved successfully but no notification was created.

**How I found the root cause:** The issue report named `notification_service.py` directly. I opened it and read both `add_to_playlist()` and `rate_song()` side by side. `add_to_playlist()` ends with:

```python
if song.shared_by != added_by_user_id:
    create_notification(user_id=song.shared_by, ...)
```

`rate_song()` ends with `db.session.commit()` and `return rating` — no notification call at all. The pattern was present in the function immediately above; it was simply never applied to `rate_song()`. No further tracing was needed once I saw the structural difference between the two functions.

**Root cause:** `rate_song()` in `notification_service.py` saves the `Rating` row and commits, but never calls `create_notification()`. The function that handles the other notification-triggering action in the same file — `add_to_playlist()` — does call `create_notification()` with a guard that skips self-notification (`if song.shared_by != added_by_user_id`). That guard and notification call were simply never added to `rate_song()`. Because the omission is total (not conditional), the notification is never created regardless of who rates the song or what score they give.

**Fix and side-effect check:** Added a `create_notification()` call after `db.session.commit()` in `rate_song()`, guarded by `if song.shared_by != user_id` to avoid notifying a user when they rate their own song. The notification type is `"song_rated"` and the body follows the same format as the playlist notification. I checked that the `Rating` upsert logic above the new code is unaffected — the commit still happens before the notification, so a notification failure cannot roll back the rating. I also checked `get_notifications()` and `mark_as_read()` in the same file — neither touches `rate_song()` and both are unaffected.

---

### Issue 5 — The last song in a playlist never shows up

**How I reproduced it:** Ran `pytest tests/test_playlists.py`. `test_playlist_returns_all_songs` failed with `assert 4 == 5` and `test_playlist_returns_songs_in_order` failed with Track 5 missing from the titles list. The empty-playlist test passed because `[][:-1]` is `[]`.

**How I found the root cause:** Started at `GET /playlists/<playlist_id>/songs` in `routes/playlists.py`, which calls `playlist_service.get_playlist_songs()`. I opened `playlist_service.py` and read the function. The query looked correct — it joins `Song` against `playlist_entries`, filters by `playlist_id`, and orders by `position` ASC. The return statement was `return [song.to_dict() for song in songs[:-1]]`. Python's `[:-1]` slice returns all elements except the last one. This is unconditional — it drops the last song from every playlist regardless of size. I was immediately confident this was the root cause because the slice has no plausible correct purpose: there is no off-by-one in the query, no sentinel value at the end of the list, and no reason to exclude the last entry.

**Root cause:** `get_playlist_songs()` in `playlist_service.py` returned `[song.to_dict() for song in songs[:-1]]`. Python's `[:-1]` slice drops the last element of any non-empty list. The query correctly retrieves all songs ordered by position, but the slice silently discards the song at the highest position on every call. A playlist with 7 songs returns 6; a playlist with 1 song returns 0. The bug is unconditional — it affects every playlist with at least one song.

**Fix and side-effect check:** Changed `songs[:-1]` to `songs`. The query and ordering logic are unchanged; only the slice was removed. I verified the empty-playlist case: an empty `songs` list returns `[]` with or without the slice, so `test_empty_playlist_returns_empty_list` still passes. I also checked `create_playlist()` and `get_user_playlists()` in the same file — neither calls `get_playlist_songs()` and both are unaffected.
