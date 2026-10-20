Every setting trackie reads, where it can come from, and its default. An annotated example lives in the repository at [`config/config.example.yml`](https://github.com/andronics/trackie/blob/main/config/config.example.yml).

### How Settings Are Resolved

Each setting has a config-file key and a `TRACKIE_*` environment variable. Every environment variable also has a **`_FILE`** variant that reads the value from a file (the Docker secrets pattern, as in qbt-rules). For each setting, the first of these that exists wins:

1. `TRACKIE_X_FILE` → contents of that file, trimmed
2. `TRACKIE_X` → the variable's value
3. `config.yml` key
4. Built-in default

The config file is `/config/config.yml` (or `$CONFIG_DIR/config.yml`). It's optional: everything can be set by environment variables alone, as the [Quick Start](Quick-Start) does.

A `_FILE` that points at a missing or unreadable file stops trackie at startup with a message naming the variable, rather than silently falling through to the next source.

### Tracker Settings

Repeat for each tracker: `ipt` (environment prefix `TRACKIE_IPT_`) and `td` (`TRACKIE_TD_`).

| Config key | Environment variable | Default | Meaning |
|------------|----------------------|---------|---------|
| `trackers.ipt.enabled` | `TRACKIE_IPT_ENABLED` | `true` | Poll this tracker. `true`, `1`, `yes`, `on` enable it; anything else disables it |
| `trackers.ipt.cookie` | `TRACKIE_IPT_COOKIE` | — | **Secret.** The browser `Cookie` header. Required when enabled |
| `trackers.ipt.base_url` | `TRACKIE_IPT_BASE_URL` | `https://iptorrents.com` / `https://www.torrentday.com` | Site address. Change it to use a mirror |
| `trackers.ipt.user_agent` | `TRACKIE_IPT_USER_AGENT` | A desktop Chrome UA | Sent with every request |
| `trackers.ipt.user_id` | `TRACKIE_IPT_USER_ID` | read from the site | Your numeric user ID, if you'd rather not have it discovered |
| `trackers.ipt.request_gap` | `TRACKIE_IPT_REQUEST_GAP` | `5` | Minimum seconds between requests to this site |
| `trackers.ipt.hnr_limit` | `TRACKIE_IPT_HNR_LIMIT` | `40` | H&Rs allowed before a warning |
| `trackers.ipt.hnr_grace` | `TRACKIE_IPT_HNR_GRACE` | `432000` IPT, `259200` TD | Seconds unseeded before a torrent counts as an H&R |
| `trackers.ipt.min_ratio` | `TRACKIE_IPT_MIN_RATIO` | `1.0` IPT, `0.3` TD | The site's minimum account ratio |
| `trackers.ipt.announce_hosts` | `TRACKIE_IPT_ANNOUNCE_HOSTS` | learned | Extra hostnames identifying this tracker. A YAML list, or comma-separated in the variable |

The site-rule settings (`hnr_limit`, `hnr_grace`, `min_ratio`) don't change what trackie does; they're passed through into each account record so consumers can compare against them. Update them if a site changes its rules. See [Supported Trackers](Supported-Trackers#site-rules).

### Sources

Where hashes come from. Each app is used only when its URL is set; see [Matching](Matching).

| Config key | Environment variable | Meaning |
|------------|----------------------|---------|
| `sources.qbittorrent.url` | `TRACKIE_QBITTORRENT_URL` | qBittorrent Web UI. Needed for Prowlarr and name matching, and to learn announce hosts |
| `sources.qbittorrent.username` | `TRACKIE_QBITTORRENT_USERNAME` | Only if qBittorrent requires a login from trackie's network. Empty = no login |
| `sources.qbittorrent.password` | `TRACKIE_QBITTORRENT_PASSWORD` | **Secret.** Use `_FILE` |
| `sources.sonarr.url` | `TRACKIE_SONARR_URL` | Sonarr (API v3) |
| `sources.sonarr.api_key` | `TRACKIE_SONARR_API_KEY` | **Secret.** Required when the URL is set |
| `sources.radarr.*` | `TRACKIE_RADARR_URL`, `_API_KEY` | Radarr (API v3) |
| `sources.readarr.*` | `TRACKIE_READARR_URL`, `_API_KEY` | Readarr (API v1) |
| `sources.lidarr.*` | `TRACKIE_LIDARR_URL`, `_API_KEY` | Lidarr (API v1) |
| `sources.prowlarr.*` | `TRACKIE_PROWLARR_URL`, `_API_KEY` | Prowlarr (API v1) |

An app with a URL but no API key stops trackie at startup. With no sources at all, matching is off: every record lands in `unmatched`, and `/health` has no `matching` section.

### Polling

| Config key | Environment variable | Default | Meaning |
|------------|----------------------|---------|---------|
| `poll.interval` | `TRACKIE_POLL_INTERVAL` | `2700` | Seconds between fetches per tracker. Values under `600` are refused |
| `poll.jitter` | `TRACKIE_POLL_JITTER` | `600` | Up to this many seconds added at random |
| `poll.max_backoff` | `TRACKIE_MAX_BACKOFF` | `21600` | Longest wait after repeated failures |
| `http.timeout` | `TRACKIE_TIMEOUT` | `30` | Seconds per HTTP request, for trackers and sources alike |

See [Polling and Failures](Polling-and-Failures).

### Storage and Logging

| Config key | Environment variable | Default | Meaning |
|------------|----------------------|---------|---------|
| `state_dir` | `TRACKIE_STATE_DIR` | `/config/state` | Last good data per tracker, and `mappings.json` |
| — | `CONFIG_DIR` | `/config` | Where `config.yml` is looked for |
| — | `TRACKIE_LOG_LEVEL` | `INFO` | `DEBUG` shows each tracker page load and where each setting came from (never its value) |

**Keep `state_dir` on a volume.** Losing `mappings.json` loses every mapping whose source history has since been deleted. Those can't be recovered.

### Full Example

```yaml
http:
  timeout: 30

poll:
  interval: 2700
  jitter: 600
  max_backoff: 21600

state_dir: /config/state

sources:
  qbittorrent:
    url: http://qbittorrent:8080
  sonarr:
    url: http://sonarr:8989
  radarr:
    url: http://radarr:7878
  prowlarr:
    url: http://prowlarr:9696
  # API keys via TRACKIE_SONARR_API_KEY_FILE etc.

trackers:
  ipt:
    enabled: true
    hnr_limit: 40
    hnr_grace: 432000
    min_ratio: 1.0
  td:
    enabled: true
    hnr_limit: 40
    hnr_grace: 259200
    min_ratio: 0.3
  # cookies via TRACKIE_IPT_COOKIE_FILE / TRACKIE_TD_COOKIE_FILE
```
