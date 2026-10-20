Contributions are welcome, especially parsers for more trackers.

### How to Contribute

1. **Fork the repository** on GitHub.
2. **Create a branch** named `dev/<short-name>`:
   ```bash
   git checkout -b dev/my-change
   ```
   Pushing a `dev/**` branch builds and publishes a testable image, `ghcr.io/andronics/trackie:dev-my-change`.
3. **Install in editable mode** with the dev tools:
   ```bash
   python -m venv .venv && . .venv/bin/activate
   pip install -e ".[dev]"
   ```
   New to the codebase? [Architecture Internals](Architecture-Internals) maps out which module does what.
4. **Make your changes** with [Conventional Commit](https://www.conventionalcommits.org/) messages (`feat:`, `fix:`, `refactor:`, `chore:`). They become the release notes; see [Release Process](Release-Process).
5. **Test** (all of these are blocking in CI):
   ```bash
   pytest
   ruff check src/ tests/ scripts/
   black --check src/ tests/ scripts/
   mypy src/trackie
   git add -A && python scripts/check-personal-data.py
   ```
6. **Push** and open a pull request against `main`.

### Code Style

- Black, line length 100; ruff for lint and import order.
- Full type hints: mypy runs with `disallow_untyped_defs`.
- Match the surrounding code: comments explain *why*, not *what*.
- Never put a secret or personal value in a log line, exception message or `repr`.

### Adding a Tracker

See [Adding a Tracker](Adding-a-Tracker) for the step-by-step.

### Reporting Issues

For a **security problem**, use a private security advisory, not a public issue. See [Security](Security#reporting-a-vulnerability).

For everything else, include:

1. **Versions:** trackie image tag, and which trackers and sources are enabled.
2. **`/health` output.** It contains no secrets, but check `last_error` messages before posting.
3. **Logs** around the problem. trackie never logs secrets, but torrent names appear; trim anything you'd rather not share.
4. **For parse errors:** the error message. **Never attach a raw saved page**; it contains your username, user ID and IP. Scrub it first (see [Testing Guide](Testing-Guide#fixtures)).
