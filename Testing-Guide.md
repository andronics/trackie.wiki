trackie has a pytest suite covering every module, run on Python 3.11, 3.12 and 3.13 in CI. This page maps what's there and how fixtures work, since they're the one part that needs care.

### Test Layout

```
tests/
├── conftest.py          # `page` fixture: loads a scrubbed saved page by name
├── helpers.py           # tracker_cfg(), app_config(), T0: shared builders
├── fixtures/
│   ├── ipt_peers.html   # scrubbed real pages, saved 2026-10-20
│   ├── ipt_hnr.html
│   ├── td_peers.html
│   ├── td_hnr.html
│   └── raw/             # git-ignored: unscrubbed originals
├── test_units.py        # sizes, durations, numbers
├── test_parsers.py      # all four parsers against the real pages, plus failure modes
├── test_fetch.py        # SiteClient against requests-mock: auth, Cloudflare, gaps, no secret leaks
├── test_config.py       # resolution order, _FILE, defaults, validation, repr hiding
├── test_snapshot.py     # record status rules, account fields, torrents/unmatched split
├── test_store.py        # atomic state files
├── test_poller.py       # schedule, backoff, zero-row guard, last-good, restart, matching hookup
├── test_sources.py      # *arr/Prowlarr/qBittorrent clients: paging, checkpoints, errors
├── test_matching.py     # every step of the matching chain, host learning, persistence
└── test_app.py          # the HTTP endpoints
```

### Running Tests

```bash
python -m venv .venv && . .venv/bin/activate
pip install -e ".[dev]"

pytest                      # everything, with coverage
pytest tests/test_parsers.py
pytest -m "not live"        # what CI runs
```

CI also runs these, and they're blocking (unlike qbt-rules, where lint is advisory):

```bash
ruff check src/ tests/ scripts/
black --check src/ tests/ scripts/
mypy src/trackie
python scripts/check-personal-data.py
```

One marker is registered, and `--strict-markers` makes an unregistered one an error:

| Marker | Meaning |
|--------|---------|
| `live` | Hits a real tracker site. Never run in CI |

### Fixtures

The parser tests run against **real pages saved from the sites**, because hand-written HTML would only test what the author already understood. Real pages carry personal data, so there's a strict workflow:

1. **Save** the page from a logged-in browser into `tests/fixtures/raw/` (git-ignored).
2. **Scrub** it:
   ```bash
   scripts/scrub-fixture.py tests/fixtures/raw/td_peers.html tests/fixtures/td_peers.html
   ```
   This reads the user ID and username from the page's own profile link and replaces them, and every public IPv4 address, with placeholders: `1000000`, `fixtureuser`, `192.0.2.x` (a documentation range). Nothing personal is hard-coded in the script.
3. **Check** it:
   ```bash
   scripts/check-personal-data.py tests/fixtures/td_peers.html
   ```
4. **Look** at the diff yourself before committing. The scripts catch IDs and IPs, not everything.

`check-personal-data.py` runs over every tracked file as CI's first job, and fails on:

- a public IPv4 address (private, loopback and documentation ranges are fine; `Chrome/130.0.0.0`-style version numbers are ignored),
- a tracker user-ID parameter (`u=<digits>`) other than the placeholder,
- any string in the `FIXTURE_DENYLIST` repository secret (your real username, IDs and IP, one per line).

A line containing `personal-data: ok` is exempt from the IP and user-ID checks, for deliberate test values such as `u=77`; the denylist still applies.

**The check scans tracked files only**, so run it after `git add`, not before.

### Writing Tests

- **Parser changes** belong in `test_parsers.py`, checked against the real fixtures: exact counts, a few hand-verified values, and the failure that the change guards against.
- **Anything that handles a secret** gets a test that the secret doesn't appear in the exception or `repr`. See `test_network_error_never_leaks_the_cookie`.
- **Poller and matcher tests** use fakes (`FakeClient`, `FakeHistory`, `FakeQbt`) and an injectable clock, never real time or network.
- Use `tests/helpers.py` builders rather than constructing config objects by hand.
