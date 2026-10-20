> **Status: planned.** trackie runs on its own today. The qbt-rules side described here is the agreed design, to be built after trackie's trial period. Field names may still change.

trackie exists so that [qbt-rules](https://github.com/andronics/qbt-rules) can make cleanup decisions on the tracker's numbers instead of qBittorrent's. The design keeps every tracker-specific detail in trackie: qbt-rules will gain one generic field namespace and know nothing about either site.

### How It Will Plug In

- **One fetch per run.** At the start of each job, qbt-rules fetches `/snapshot` once, just as it snapshots `stats.*`. Never once per torrent.
- **Looked up by hash.** A torrent's `tracker.*` fields come from `torrents.<its hash>` in the snapshot.
- **Fails safe.** If trackie is unreachable, the data is older than `max_age`, or the torrent has no record, any condition using `tracker.*` raises qbt-rules' `DataNotReadyError`. The rule **skips** that torrent rather than evaluating as false or true. A rule can never delete a torrent because trackie was down.

Planned configuration in qbt-rules' `config.yml`:

```yaml
integrations:
  tracker_companion:
    url: http://trackie:8080
    max_age: 3h        # older snapshots count as no data
```

### Planned Fields

**Per torrent** (from its record):

| Field | From |
|-------|------|
| `tracker.status` | `status`: `required`, `satisfied` or `hnr` |
| `tracker.remaining` | `remaining_s` |
| `tracker.seed_time` | `seed_time_s` |
| `tracker.uploaded`, `tracker.downloaded` | `uploaded_b`, `downloaded_b` |
| `tracker.ratio` | `ratio` |
| `tracker.gap` | `gap_b` |
| `tracker.name`, `tracker.id` | `name`, `tracker_id` |
| `tracker.match` | `match`: `exact` or `fuzzy` |
| `tracker.age` | seconds since `seen_at` |

**Per account** (found from the torrent's tracker URL via `announce_hosts`, so it works even for unmatched torrents):

| Field | From |
|-------|------|
| `tracker.account.ratio`, `.min_ratio` | `ratio`, `min_ratio` |
| `tracker.account.ratio_ok` | `ratio >= min_ratio` |
| `tracker.account.hnr_count`, `.hnr_limit` | `hnr_count`, `hnr_limit` |
| `tracker.account.uploaded`, `.downloaded`, `.bonus` | account totals |
| `tracker.account.age` | seconds since the account was read |

### Example Rules

Remove torrents only when the tracker agrees, and only on an exact match:

```yaml
- id: remove-tracker-satisfied
  meta:
    description: "Delete torrents the tracker says are fully seeded"
  context: nightly-cleanup
  conditions:
    all:
      - field: tracker.status
        operator: ==
        value: satisfied
      - field: tracker.match
        operator: ==
        value: exact
  actions:
    - type: delete_torrent
      params:
        delete_files: true
```

Rescue a Hit & Run that's still in the client:

```yaml
- id: rescue-hit-and-run
  meta:
    description: "Force-seed anything the tracker lists as a Hit & Run"
  conditions:
    all:
      - field: tracker.status
        operator: ==
        value: hnr
  actions:
    - type: force_start
    - type: add_tag
      params:
        tags: [hnr-rescue]
```

Hold back deletes while an account is under the site minimum. Place it **before** the delete rule, with `stop_on_match`:

```yaml
- id: hold-while-account-ratio-low
  meta:
    description: "Keep uploading torrents while account ratio is below the site minimum"
  stop_on_match: true
  conditions:
    all:
      - field: tracker.status
        operator: ==
        value: satisfied
      - field: tracker.account.ratio_ok
        operator: ==
        value: false
      - field: info.upspeed
        operator: ">"
        value: 0
  actions:
    - type: add_tag
      params:
        tags: [ratio-builder]
```

Durations are seconds: compare them with numeric operators (`tracker.remaining <= 3600`). qbt-rules' `older_than`/`newer_than` operators take timestamps, not durations.

### Until Then

You can already use trackie's data by hand or from a script. See [HTTP API Reference](HTTP-API-Reference#quick-checks) for ready-made `jq` queries.
