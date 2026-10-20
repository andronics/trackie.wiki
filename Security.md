trackie holds the keys to your tracker accounts (session cookies) and read access to your *arr apps (API keys). It also handles pages full of personal data: your username, user ID and home IP address. This page covers what to lock down and what trackie does to keep those things contained.

### Threat Model

- **A tracker cookie is your account.** Anyone with it can browse as you, download as you, and change your settings. Losing one is as bad as losing your password, and on some sites worse: a stolen session can get an account banned for "sharing".
- **trackie only reads.** It never posts a form, clicks a button, zaps an H&R or changes anything on a tracker, in qBittorrent or in the *arr apps. A bug in trackie can serve wrong data; it can't delete a torrent.
- **What it serves is low-value but personal.** `/snapshot` contains torrent names, tracker torrent IDs and account stats. Not secrets, but not something to publish either. trackie never includes your user ID, IP address or username in its output.

### Network Exposure

trackie has **no authentication** on `/snapshot` or `/health`. That's deliberate: it's meant to sit on an internal Docker network next to the one or two services that read it.

- Don't add a `ports:` mapping unless you need to reach it from the host, and then bind it to `127.0.0.1` (`"127.0.0.1:8080:8080"`).
- Don't put it behind a public reverse proxy route. If you really need remote access, put authentication in front of it at the proxy.

### Cookies and API Keys

Every secret can be given three ways; use the first:

```bash
# 1. File (Docker/Compose secret) — preferred
TRACKIE_IPT_COOKIE_FILE=/run/secrets/ipt_cookie

# 2. Environment variable — visible in `docker inspect`; avoid
TRACKIE_IPT_COOKIE='uid=…; pass=…'

# 3. config.yml — the file then holds a secret; avoid
```

The same applies to `TRACKIE_<APP>_API_KEY_FILE` and `TRACKIE_QBITTORRENT_PASSWORD_FILE`. See [In-Depth Configuration](In-Depth-Configuration#how-settings-are-resolved).

What trackie does with them:

- **Never logs a value.** Debug logging records *where* a setting came from (`from file /run/secrets/…`), never what it is.
- **Never puts them in errors.** A network failure is reported as `ConnectionError fetching /seed_back.php`, not with the request attached. Tests check this.
- **Hides them from `repr`.** Config objects print as `TrackerConfig(key='ipt', enabled=True, …)` with no cookie, so a traceback or debugger can't leak one.
- **API keys go in headers**, never URLs, so they can't end up in a proxy or server access log.

**Rotating:** update the secret file and recreate the container (`docker compose up -d trackie`). Log out of the tracker in your browser only *after* taking a fresh cookie; logging out usually invalidates the cookie trackie has.

### Personal Data in Saved Pages

Saved tracker pages contain your **username, user ID and home IP**, on nearly every row. The repository is set up so they can't be committed by accident:

- `data/` and `tests/fixtures/raw/` are git-ignored: raw pages go there.
- `scripts/scrub-fixture.py` turns a raw page into a fixture, replacing the user ID, username and every public IP with placeholders (`1000000`, `fixtureuser`, `192.0.2.x`).
- `scripts/check-personal-data.py` runs first in CI and **fails the build** if any committed file contains a public IPv4 address or a tracker user ID other than the placeholder.
- An optional repository secret, `FIXTURE_DENYLIST`, lists your real username, IDs and IP (one per line). The check then also fails on those exact strings, without them ever appearing in the repository.

See [Testing Guide](Testing-Guide#fixtures) for the workflow.

### Site Etiquette

Your account's standing is the thing trackie exists to protect, so it's deliberately gentle:

- Two page loads per tracker per cycle, at least 5 seconds apart.
- A minimum poll interval of 10 minutes is enforced; the default is 45-55.
- Exponential backoff to 6 hours on errors, so an outage or an expired cookie doesn't hammer the site.
- No retries within a cycle, and no fetches triggered by consumers.
- A real browser User-Agent string.

Check your trackers' rules on automated access before enabling it. trackie can't know if a site changes its policy.

### Reporting a Vulnerability

Open a private security advisory on the repository (**Security → Report a vulnerability**) rather than a public issue.
