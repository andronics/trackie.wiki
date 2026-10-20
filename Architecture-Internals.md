This page maps the codebase: which module does what, and how one polling cycle moves through them. For the user-facing view of the same flow, see [How It Works](How-It-Works).

### Module Map

| Module | Responsibility |
|--------|-----------------|
| `app.py` | Flask app factory, run under Gunicorn (`trackie.app:create_app()`). Loads config, builds the matcher and poller, starts the poller thread, serves `/snapshot` and `/health` |
| `config.py` | Loads `config.yml` and `TRACKIE_*` variables with `_FILE` secret support (see [In-Depth Configuration](In-Depth-Configuration)). Config objects hide secrets from `repr` |
| `sites.py` | One `Site` per tracker: base URL, page paths, parser functions, default site rules, and the pattern that finds a tracker ID in a URL. **The only place tracker-specific facts live outside the parsers** |
| `parsers/models.py` | What parsers return: `PeerRow`, `HnrRow`, `AccountStats`, `PeersPage`, `HnrPage`, and `ParseError` |
| `parsers/common.py` | Shared parsing helpers: header-indexed columns, "session (lifetime)" cells, "to go" durations, the lxml-backed soup |
| `parsers/ipt.py`, `parsers/td.py` | One `parse_peers` and one `parse_hnr` per site, plus `parse_account` for the page header |
| `units.py` | Sizes (binary units) to bytes, durations to seconds, numbers with commas or `---` |
| `fetch.py` | `SiteClient`: cookie and User-Agent headers, the request gap, login/Cloudflare detection, H&R-then-Peers order, user ID discovery. Raises `AuthError` / `FetchError` |
| `snapshot.py` | Joins Peers and H&R rows into records with a status; builds account records; `assemble()` splits records into `torrents` and `unmatched` |
| `sources.py` | Read-only clients: `ArrClient` (Sonarr/Radarr/Readarr/Lidarr), `ProwlarrClient`, `QbtClient`. Paged, incremental history reads |
| `matching.py` | `Matcher`: the matching chain, announce host learning, and `MappingStore` (`mappings.json`) |
| `poller.py` | `Poller`: per-tracker schedule, backoff, the zero-row guard, last-good state, triggers matching, builds `/health` |
| `store.py` | `StateStore`: each tracker's last good section as `state/<tracker>.json`, written atomically |
| `__version__.py` | Single source of the version; see [Release Process](Release-Process) |

### Process Model

One container, one Gunicorn worker, four threads. The worker count is fixed at **1** on purpose: the poller runs inside the worker process, and a second worker would mean a second poller fetching the same pages. Threads serve HTTP requests concurrently; the poller is a separate daemon thread that wakes every 30 seconds to see whether a tracker is due.

### One Cycle, Module by Module

1. `Poller.run_due()` finds a tracker whose `next_poll` has passed and calls `poll(key)`.
2. `SiteClient.fetch()` loads the Hit & Run page, hands it to `site.parse_hnr`, reads the user ID from the profile link, waits out the request gap, then loads and parses Peers.
3. `check_plausible()` applies the zero-row guard against the previous section.
4. `snapshot.tracker_section()` turns the two pages into a plain-dict **section** (account plus records). Sections are JSON-ready, which is what makes persistence trivial.
5. `StateStore.save()` writes the section; the poller swaps it into the tracker's state under a lock.
6. `Poller.match()` passes every tracker's records to `Matcher.refresh()`: *arr histories, Prowlarr titles, the qBittorrent list, host learning, name matching, then `MappingStore.save()`. The report is published only once the pass completes.
7. On request, `Poller.snapshot()` calls `assemble()` with the current sections and the matcher, which looks up each record's mapping. `/health` reads the same state.

Any exception in steps 2-5 is caught per tracker and recorded as an `error_kind`, so one tracker's failure never stops another's, and nothing replaces good data. See [Polling and Failures](Polling-and-Failures).

### Design Rules

- **Fail loudly, serve safely.** Parsers raise rather than return empty; the poller catches and keeps the old data. "No rows" must be a deliberate, checked outcome.
- **Tracker facts in `sites.py` and the parsers only.** Everything downstream works on tracker-neutral rows and records.
- **No secrets in strings.** Exceptions are re-raised `from None` with a message built from safe parts; config objects have a custom `__repr__`.
- **No personal data out.** Parsers drop the user and IP columns; records and accounts never carry a user ID.
