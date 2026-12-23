# StreamDesk

A Windows desktop application that manages your streaming website **from your own PC**. It imports M3U/M3U8
playlists, separates Live TV / Movies / Series, cleans titles, removes duplicates, keeps adult content out, verifies
every stream concurrently, finds posters and descriptions, and publishes only the finished, approved content to your
website through an authenticated API.

> **Heavy work stays on your PC.** Importing, parsing, title cleaning, duplicate detection and stream checking all run
> locally. Your Kamatera server only receives, stores and serves the final result. The app contains **no passwords of
> its own**: it holds what you give it - one revocable API token and, only if you choose full database access, its own
> database login and the website's key - encrypted with Windows DPAPI for your Windows account.

> **Use only content you are authorised to manage.** StreamDesk asks you to confirm authorisation for every playlist
> you add, never tries to get around provider logins or access restrictions, and reports blocked streams as
> blocked/unhealthy.

## Quick start

1. Install Python 3.12 (tick *Add python.exe to PATH*) — only needed to build. (3.10 – 3.13 are the best-tested versions;
   3.14 and 3.15 work from version 1.0.1 on but are less tested.)
2. Double-click **`build.bat`** → `dist\StreamDesk\StreamDesk.exe` (details: [docs/INSTALL_AND_BUILD.md](docs/INSTALL_AND_BUILD.md)).
   No build wanted? Double-click `run_from_source.bat`.
3. **Settings** → website address + API token → **Synchronization → Test connection**.
4. **Import Playlists** → add a playlist you are authorised to use → **Run full workflow**.
5. Review the report and the **Preview (dry run)**, then **Publish now**.

## What is in the box

| Page | What it does |
|---|---|
| **Dashboard** | library and health counts, running tasks, resume/discard of interrupted jobs, one-click shortcuts |
| **Import Playlists** | files or URLs, any size (streamed, never loaded into memory), progress, cancel/resume, **Run full workflow** (import → clean → content filter → duplicates → verify → artwork → report → preview/publish) |
| **Live TV / Movies / Series** | search, filters (status, category, duplicates, blocked), sorting, edit, multi-select, delete, remove offline, **Find artwork**; handles 100 000+ rows (paged) |
| **Stream Verification** | concurrent checker (default 100, up to 2000 workers), per-host limits, retries, timeouts, depth; proves real media, not just HTTP 200 |
| **Title Cleaner** | rule-driven cleaning with live before/after preview, custom rules, protected phrases, one-click **Undo** |
| **Categories** | counts and health per category, enable/disable (disabled categories are hidden on the site), rename, merge |
| **Synchronization** | connection test, **Preview (dry run)**, **Publish now** (through the website's API, or straight to its database), history, per-item results, queued deletions, **Moved to a new website…** |
| **Website Library** | *(full access)* every title, episode and stream on the website: edit details, publish/unpublish, show/hide/unblock/re-address/delete streams |
| **Accounts** | *(full access)* the website's accounts: add, edit, roles, password reset, sign out everywhere, delete |
| **Database** | *(full access)* every table of the website's database, cell editing, rows, and an SQL console with undo-by-default |
| **Activity Logs** | searchable log, follow mode, export |
| **Settings** | connection, website database (read only / full access), performance presets, publishing/safety, content filter, artwork and descriptions (optional TMDB key), restore from backup |

**New in 1.3.2:** **Moved to a new website…** on the Synchronization page. When your website moves to a new server
or is set up again, StreamDesk forgets what it sent to the old one, so the next publish sends every approved entry
again (the website recognises streams it already has, so nothing is added twice). The connection test points to it
when the website has none of the entries StreamDesk remembers publishing. See
[docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md#moved-your-website-to-a-new-server).

**New in 1.3.1:** the library no longer leaves a huge `streamdesk.db-wal` behind (1.3.0 could leave many gigabytes).
The first start empties it - without losing a change - it stays under 64 MB while StreamDesk works and is removed when
StreamDesk closes. See [CHANGELOG.md](CHANGELOG.md).

**New in 1.3.0:** full access to your website's database through the secure tunnel - the Website Library, Accounts and
Database pages, and publishing straight to the database (exactly what the website's API would store, checked side by
side against the website's own code). And a new look in the website's colours. See
[docs/WEBSITE_DATABASE.md](docs/WEBSITE_DATABASE.md) and [CHANGELOG.md](CHANGELOG.md).

**New in 1.2.0:** adult/XXX content is not imported and never published (and removed from the website if an earlier
version put it there); posters, backgrounds and descriptions are looked up by StreamDesk (TVmaze, Wikidata/Wikipedia,
optional TMDB) so the website needs no background worker; a newer successful check is passed on to the website so a
stream it hid after a viewer's failed playback comes back. See [docs/CONFIGURATION.md](docs/CONFIGURATION.md).

### How a stream is judged

* **Healthy** – real media was seen: an MPEG-TS packet train, an MP4/MKV/AVI/FLV container, or an HLS playlist whose
  segment downloads and is media. HTML pages, JSON/text errors and empty 200 responses are **unhealthy**.
* **Uncertain** – timeouts, stalls, resets, 5xx: not condemned on one bad moment. After *N* failed runs
  (default 3) it becomes unhealthy ("repeated failure").
* **Unhealthy** – definitive (404, 403, wrong content, bad manifest…). Every result has a reason you can read.

### Title cleaning examples

```
[Provider] *** THE.MATRIX.1999.1080P.WEB-DL ***   ->   The Matrix (1999)
[IPTV] SPORT TV 1 HD | PORTUGAL                   ->   Sport TV 1 HD     (country: Portugal)
```
The cleaner works from the original title every time, keeps the year / country / language / season / episode as
fields instead of discarding them, flags risky results for review, and every *Apply* can be undone.

### Safety

Dry-run preview before publishing · server **and** local backups before changes · one server transaction per request
(dry-run = rollback) · idempotent writes keyed by a stable id (a retried or resumed publish cannot duplicate) ·
offline streams are **hidden**, never deleted · deletes only when you queue *and* confirm them · token never in files,
logs or settings · HTTPS required (redirects are never followed, so the token cannot be forwarded) · interrupted
imports/verifications/publishes resume from a checkpoint · detailed logs.

## Connecting your website — important

Your website's source code was not available when this was written, so StreamDesk does **not** assume any of your
tables or endpoints. It talks to a small, documented **Sync API**: [docs/SYNC_API.md](docs/SYNC_API.md). A working
**reference server** ([server_reference/](server_reference/)) shows exactly what to implement. To go live, the API
must be added to your existing backend (section 11 of that document) — a small job once the backend is known.
Until then you can run the complete application against the reference server.

## Documentation

* [docs/WEBSITE_DATABASE.md](docs/WEBSITE_DATABASE.md) – connect to your website's database (full access or read only, secure tunnel): every value and where it comes from

* [docs/INSTALL_AND_BUILD.md](docs/INSTALL_AND_BUILD.md) – requirements, building the .exe, first start, data locations, updating
* [docs/CONFIGURATION.md](docs/CONFIGURATION.md) – every setting explained, performance tuning, cleaner rules
* [docs/SYNC_API.md](docs/SYNC_API.md) – the website API contract and how to port it
* [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) – problems and fixes

## Project layout

```
build.bat  run_from_source.bat  StreamDesk.spec  requirements*.txt  run_streamdesk.py
streamdesk/core/   engine: m3u parser, classifier, cleaner, verifier, HLS/sniffing, transport (aiohttp), importer,
                   sync client + publisher, task manager, SQLite store, settings, secrets; the website database:
                   PostgreSQL client (pgwire), tunnel, website encryption (lumecrypt) and rules (lume_rules),
                   publishing straight to the database (directsite), the website pages' operations (lumedb)
streamdesk/ui/     PySide6 interface (main window, 14 pages, widgets, icons, theme)
streamdesk/selftest.py   `StreamDesk.exe --selftest` (run automatically by build.bat)
server_reference/  reference implementation of the website API (Flask + SQLite) – not your website
tests/             unit + end-to-end tests (real local HTTP servers) and UI smoke tests
tools/make_icon.py assets/streamdesk.ico
```

## What has been verified, and what has not

Be aware of the limits of how this was produced: it was written and tested in a Linux environment without Windows,
PySide6 or aiohttp installed.

* **Verified here:** the whole engine — M3U parsing, classification, cleaning, duplicate handling, verification logic
  (real local HTTP servers serving TS, HLS, HTML pages, 404s, redirects, stalls), import with resume, publish
  (create/update/hide/delete, dry-run, backups, retries) end to end against the reference server: 41 automated tests,
  repeated runs stable. The 11-page UI's logic and wiring: 16 smoke tests against a Qt *stand-in*. Python 3.15's
  `lazy_import` problem is covered by 9 regression tests that simulate it (it could not be run on a real Python 3.15 here).
* **Website database (1.1.0), verified here:** the read-only PostgreSQL client against a real PostgreSQL 16 server
  (SCRAM, MD5, TLS, read-only enforcement, timeouts, 38 tests); table discovery and column mapping on realistic schemas,
  including Prisma-style camelCase and separate movie/series tables (37 tests); the website import (21); safe matching
  with the reference API (23); the whole chain database → import → verify → publish without a single copy (12); the
  tunnel helper with a stand-in `ssh` (9); the library upgrade (2); taking over and switching off the website's own playlists (3); the new screens on the Qt stand-in (6).
  **Not verified:** your real database schema (StreamDesk discovers it at run time and shows a preview), PostgreSQL 17
  (same protocol as 16), Windows' own `ssh.exe`, and whether your website API supports `adopt_id`.
* **Full access (1.3.0), verified on Windows 10** with Python 3.15.2, PySide6 6.12 and a real PostgreSQL 17.12 holding the
  Lume website's own structure (created by its own migrations): publishing straight to the database against the
  website's own desktop-API code on two identical databases (same answers to 66 items in 8 requests, same rows in every
  table, including the website's triggers); the website's rules against its own functions (201 comparisons: titles,
  genres, 55 tricky web addresses, hashes, the adult filter, passwords both ways); the encryption against values the
  website encrypted; the login script; every Website / Accounts / Database action with the real Qt; the whole suite
  (251 tests plus 23 UI tests on the Qt stand-in) and the PyInstaller build's self-test. **Not verified:** your server
  itself - its real data, the tunnel to it with Windows' `ssh.exe`, and how fast publishing is over your connection.
* **First run on Windows (Python 3.15):** the interface renders correctly under the real PySide6. It also exposed the
  Python 3.15 incompatibility described in [CHANGELOG.md](CHANGELOG.md) (version 1.0.1 fixes it).
* **Not verified by the author:** the production **aiohttp** transport against a real HTTPS website, the PyInstaller
  build and Windows DPAPI. `build.bat` closes that gap on your PC: it runs a self-test of those parts on the finished
  `.exe` and fails loudly if something is wrong.
* **Not possible without your site:** the real integration. The Sync API is a contract plus reference server, not your
  actual backend.
* The `.exe` is not code-signed, so Windows SmartScreen will warn on first start (*More info → Run anyway*).
* **Known limitations of version 1:** an entry's type (live / movie / series) cannot be changed by hand after import;
  one API token (no per-user accounts); playlists are read as UTF-8 / UTF-16; the verifier checks reachability and real media
  from *your* PC and IP — it cannot tell whether a stream would play from a different network.
# streamcheck
# streamcheck
# streamcheck
