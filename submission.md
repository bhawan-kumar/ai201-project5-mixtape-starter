# Mixtape Bug Hunt Submission

## AI Usage

I set up the repository locally and used AI to help understand the assignment requirements, Windows PowerShell setup steps, and the overall structure of the Mixtape codebase. During Milestone 1, I used AI as a guide for codebase orientation, not for making code changes. I went through the main files individually, including the README, app setup, models, routes, and services, and used AI to help interpret what each file was responsible for and how the pieces connected. I verified the setup myself by running the Flask app locally.

## Codebase Map

### Main files and roles

- `app.py`: This file creates the Flask application using the `create_app()` factory function. It configures the SQLite database, initializes SQLAlchemy, registers the route blueprints, and creates the database tables inside the app context.

- `models.py`: This file defines the database models and association tables used by the app. The main models are `User`, `Song`, `Tag`, `ListeningEvent`, `Rating`, `Playlist`, and `Notification`. It also defines join tables for friendships, song tags, and playlist entries. The playlist entries table includes a `position` column, so playlist songs have an explicit order instead of relying only on insertion order.

- `routes/songs.py`: This route file handles song-related HTTP endpoints. It includes routes for searching songs, getting song details, rating a song, and recording that a user listened to a song. The route functions mainly read request data, validate required inputs, call service functions, and return JSON responses.

- `routes/playlists.py`: This route file handles playlist-related endpoints. It includes routes for creating playlists, getting playlist metadata, getting a playlist's songs, and adding a song to a playlist. It delegates playlist retrieval to `playlist_service.py` and playlist-add behavior to `notification_service.py`.

- `routes/users.py`: This route file handles user-related endpoints. It includes routes for getting a user profile, getting a user's listening streak, getting notifications, and marking notifications as read.

- `routes/feed.py`: This route file handles feed-related endpoints. It includes routes for the Friends Listening Now feed and the general activity feed. It delegates the actual feed logic to `feed_service.py`.

- `services/streak_service.py`: This service contains the logic for recording listening events and updating a user's listening streak. It decides whether a listen should start a streak, keep the same streak, increment the streak, or reset it.

- `services/feed_service.py`: This service builds the Friends Listening Now feed and the general activity feed. It looks up a user's friends, queries listening events, orders them by recency, and formats the feed response.

- `services/search_service.py`: This service contains song search logic. It searches songs by title or artist and returns song dictionaries with their associated tags.

- `services/notification_service.py`: This service handles notification-related behavior. It creates notifications, retrieves notifications, marks notifications as read, handles the side effect when a song is added to a playlist, and saves song ratings.

- `services/playlist_service.py`: This service handles playlist creation, playlist metadata retrieval, user playlist retrieval, and retrieving songs from a playlist in playlist order.

- `seed_data.py`: This script resets and populates the database with sample data, including users, friendships, songs, tags, playlists, listening events, streak values, and example notifications. It gives the app realistic test data for reproducing the reported issues.

- `tests/`: This folder contains tests for the streak, search, and playlist features. These tests are useful for checking whether the bug fixes work and whether related behavior still works after changes.

### Data flow example: rating a song

1. A client sends a `POST` request to `/songs/<song_id>/rate` with a JSON body containing `user_id` and `score`.
2. The route in `routes/songs.py` reads the JSON body and checks that both `user_id` and `score` were provided.
3. The route calls `rate_song(user_id, song_id, score)` from `services/notification_service.py`.
4. The service validates that the score is between 1 and 5.
5. The service loads the song and the user from the database.
6. The service checks whether the user has already rated that song.
7. If a rating already exists, the service updates the existing score. If not, it creates a new `Rating` record.
8. The service commits the rating change to the database and returns the rating object.
9. The route converts the rating to JSON and returns it to the client.

### Data flow example: viewing playlist songs

1. A client sends a `GET` request to `/playlists/<playlist_id>/songs`.
2. The route in `routes/playlists.py` calls `get_playlist_songs(playlist_id)` from `services/playlist_service.py`.
3. The service first checks whether the playlist exists.
4. The service queries songs joined through the `playlist_entries` association table.
5. The query orders songs by the `position` column in `playlist_entries`, which means the API should return songs in playlist order.
6. The service converts each song into a dictionary and returns the list to the route.
7. The route returns a JSON response containing the songs and a count.

### Patterns noticed

- The project uses a route/service split. Route files handle HTTP input and response formatting, while service files contain most of the business logic.
- The database structure is centralized in `models.py`, and most models include a `to_dict()` method so routes can return JSON easily.
- The app is organized by feature area: songs, playlists, users, feed, notifications, and streaks.
- The README says the bugs live in the `services/` layer, so a good debugging strategy is to start at the affected route, follow the service call, and then inspect the service logic carefully.
- Several features have side effects. For example, listening to a song also updates a streak, and adding a song to a playlist can also create a notification for the original sharer.
- The seed data is important because it creates realistic conditions for reproducing the bugs, including friendships, playlists, listening events, tags, streaks, and notifications.

## Root Cause Analyses

I chose to fix Issues #1, #4, and #5. I originally planned to fix #3 (search duplicates) instead of #4, but during reproduction I found it doesn't actually manifest in this environment — see the note below — so I swapped in #4.

### Note on Issue #3 (not fixed — could not reproduce)

`search_songs()` in `search_service.py` does an `outerjoin` against the `song_tags` table with no `.distinct()`, so a song with 3 tags produces 3 physical join rows — confirmed at the raw SQL level via a manual `SELECT`, which returned 3 rows for "Crown Heights Anthem" (one per tag). However, calling `search_songs("Anthem")` — both directly and via `GET /songs/search?q=Anthem` on the running app — returned only 1 result, not 3, and all 5 tests in `tests/test_search.py` currently pass, including the one asserting no duplicates. The reason: `db.session.query(Song)...all()` (SQLAlchemy's legacy `Query` API) automatically deduplicates hydrated entities by primary key, which masks the row fan-out from the join in this SQLAlchemy version (2.0.51). Since I couldn't trigger the actual user-visible symptom, I set this aside per the project instructions and fixed Issue #4 instead.

### Note on an additional (6th, unlisted) bug found during reproduction

While reproducing Issue #5, I needed a working "control case" for song-add and called `add_to_playlist()` (the function behind `POST /playlists/<id>/songs`) with a song not already in the playlist. It raised `sqlalchemy.exc.IntegrityError: NOT NULL constraint failed: playlist_entries.position`, and I confirmed the same 500 error through the live HTTP endpoint. Root cause: `Playlist.songs` is a plain many-to-many relationship over `playlist_entries`, and `playlist.songs.append(song)` only populates `playlist_id`/`song_id` — never `position` or `added_by`, both `nullable=False` with no default. This is a distinct bug from Issue #5's `songs[:-1]` slice and isn't one of the 5 tracked issues, so per project scope I did not fix it — noting it here only as an observed side-finding. To reproduce Issue #5 itself, I worked around this by inserting playlist rows directly (the same technique `seed_data.py` already uses).

### Issue #1 - My listening streak keeps resetting

#### How I reproduced it

I worked in a Python shell against the app context rather than the HTTP API, so I could control the exact dates involved (today's real date isn't a Sunday). Using the seeded user `kenji` (whose seed `listening_streak` is 12, matching the report), I set `last_listened_at` to a Saturday (2024-06-15) and `listening_streak` to 12, then called `update_listening_streak(kenji, sunday)` with `sunday = 2024-06-16 09:00 UTC` — mirroring kenji's exact timeline of "listened Saturday, then Sunday morning." The streak dropped from 12 to 1 instead of incrementing to 13, reproducing the report exactly. I rolled back the session afterward so no seed data was mutated. This is also independently confirmed by the pre-existing test `tests/test_streaks.py::test_streak_increments_on_sunday`, which failed with `assert 1 == 2` before the fix.

#### How I found the root cause

`GET /users/<id>/streak` in `routes/users.py` calls `get_streak()` in `services/streak_service.py`, which just returns the already-stored `user.listening_streak` — so the bug had to be in how the streak gets *written*, not read. That pointed to `record_listening_event()`, which calls `update_listening_streak(user, now)`. Reading that function's docstring first: the stated rule is purely based on `days_since_last` (0 = same day, no change; 1 = consecutive day, increment; more than 1 = reset). Reading the actual `if/elif/else` block against that docstring, line 73 stood out immediately: `elif days_since_last == 1 and today.weekday() != 6:` — an extra condition with no basis in the documented rule. I confirmed this was the exact cause by running the function directly with controlled Saturday/Sunday datetimes (see reproduction above) and watching the streak drop to 1 specifically when `today.weekday() == 6`.

#### The root cause

Python's `datetime.weekday()` returns `6` for Sunday (Monday=0 ... Sunday=6). The consecutive-day increment branch was written as `elif days_since_last == 1 and today.weekday() != 6`, meaning it only takes the increment path if the listen is consecutive *and* today is not a Sunday. Any consecutive-day listen that happens to land on a Sunday fails this compound condition and falls through to the `else` branch, which unconditionally resets `listening_streak` to 1 — regardless of whether a day was actually skipped. This matches kenji's report precisely: both resets happened on a Sunday, and the streak "worked again" the very next day because Monday's `weekday()` is 0, so the (buggy) condition passed and incremented normally from the just-reset value of 1.

#### My fix and side-effect check

Removed the erroneous `and today.weekday() != 6` clause in `services/streak_service.py`, so the branch now reads `elif days_since_last == 1:` — matching the documented rule exactly (day-based, not weekday-based).

Side-effect check:
- Ran the full `tests/test_streaks.py` suite: all 5 tests pass, including `test_streak_increments_on_sunday` (previously failing).
- Ran the full project test suite (`pytest tests/`): no new failures introduced; the only failures remaining are the pre-existing, not-yet-fixed `test_playlists.py` failures for Issue #5.
- Manually verified boundary behavior on both sides of the fix: Sunday→Monday still increments correctly (unaffected by the fix, confirms Monday was never broken), Friday→Sunday (skipping Saturday) still correctly resets to 1 (the `else` branch is untouched by this fix), and listening twice on the same Sunday still correctly makes no change (the `days_since_last == 0` branch is untouched).
- Grepped the codebase for other consumers of `listening_streak`/`weekday` — only `streak_service.py`, `models.py` (column definition), `seed_data.py` (initial values), and the tests reference it, so no other feature depends on the old behavior.

### Issue #4 - I got notified when a friend added my song to a playlist but not when they rated it

#### How I reproduced it

Using seeded users `simone` (who shared "Crown Heights Anthem") and `nova` (her friend), I called `get_notifications(simone.id)` to confirm a baseline of 0 notifications, then called `rate_song(nova.id, simone_song.id, 5)` directly and checked `get_notifications(simone.id)` again — still 0 notifications, even though the `Rating` row itself saved successfully. As a control, I called `add_to_playlist()` with the same pair of users and confirmed that path *does* create a notification for simone, proving the notification pipeline works correctly in general and that the rating path specifically never triggers it. I rolled back all test mutations afterward. I later re-verified the same behavior live, through the actual HTTP endpoints (`POST /songs/<id>/rate` then `GET /users/<id>/notifications`), using kenji rating darius's song "Block Party" — cleaning up the resulting test rows afterward so the seed data was left unchanged.

#### How I found the root cause

Starting from `POST /songs/<song_id>/rate` in `routes/songs.py`, which calls `rate_song()` in `services/notification_service.py`. Since Issue #4's working half (playlist-add notifications) lives in the same file, I read `add_to_playlist()` first as the known-good pattern: it performs its primary action (adding the song to the playlist), then ends with an explicit block — `if song.shared_by != added_by_user_id: create_notification(...)` — that notifies the original sharer. I then read `rate_song()` top to bottom: it validates the score, loads the song and rater, saves or updates the `Rating`, commits, and returns. There is no equivalent block afterward at all — no `create_notification` call anywhere in the function. Comparing the two functions line-by-line (as the project hint suggested) made it clear this wasn't a broken condition to fix, but an entire step that was never written.

#### The root cause

`rate_song()` in `services/notification_service.py` persists the `Rating` record and returns, but never calls `create_notification()`. This is structurally different from `add_to_playlist()`, which performs its primary action *and* separately notifies the song's original sharer afterward. The rating feature was implemented without the second half of that pattern — there's no missing `if`, no wrong comparison, the notification-creation call is simply absent. That's why ratings save successfully (visible on the song) while silently producing zero notifications for anyone.

#### My fix and side-effect check

Added a notification block at the end of `rate_song()`, in `services/notification_service.py`, mirroring `add_to_playlist()`'s exact pattern: `if song.shared_by != user_id: create_notification(user_id=song.shared_by, notification_type="song_rated", body=f"{rater.username} rated your song '{song.title}' {score} stars.")`. This only fires when the rater isn't the song's original sharer, consistent with the existing playlist-add guard.

Side-effect check:
- Verified cross-user rating now produces exactly one new notification with the expected body text.
- Verified self-rating (a user rating their own shared song) produces **no** notification, matching the existing self-guard behavior in `add_to_playlist()`.
- Verified that updating an existing rating (rating the same song again) still fires a new notification each time, consistent with how `add_to_playlist()` behaves on repeat calls (its notification block isn't gated on whether the song was newly added).
- Ran the full test suite (`pytest tests/`): no new failures; same 2 pre-existing `test_playlists.py` failures as before (Issue #5, not yet fixed), all other tests still pass.
- Confirmed the fix end-to-end through the live Flask server (`POST /songs/<id>/rate` then `GET /users/<id>/notifications`), not just in a Python shell, and cleaned up the resulting test rows afterward so the seed database was left unchanged.

