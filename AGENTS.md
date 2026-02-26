# AGENTS.md

## Cursor Cloud specific instructions

### Overview

RobinhoodBot is a Python CLI trading bot that uses Golden Cross / Death Cross (50-day vs 200-day SMA) strategy to buy/sell stocks via the Robinhood API. It is a single-process Python script with no backend services, databases, or containers.

### Key files

- `robinhoodbot/main.py` — entry point, calls `scan_stocks()` at module level after login
- `robinhoodbot/config.py` — gitignored credentials file (copy from `config.py.sample`)
- `robinhoodbot/misc.py` — matplotlib charting utilities
- `robinhoodbot/tradingstats.py` — trade history JSON read/write
- `requirements.txt` — Python dependencies
- `.github/workflows/pylint.yml` — CI lint workflow

### Running the application

The bot requires real Robinhood credentials. Without them, it will fail at `r.login()` with "Please enter a valid email address." To run:

1. `cp robinhoodbot/config.py.sample robinhoodbot/config.py`
2. Edit `robinhoodbot/config.py` with real `rh_username` and `rh_password`
3. `cd robinhoodbot && python3 main.py`

Set `debug=True` in config to prevent actual trades; set `plot=False` to skip matplotlib chart display (requires a display server).

### Lint

The CI runs pylint on all tracked `.py` files:

```
pylint $(git ls-files '*.py')
```

The codebase has pre-existing pylint warnings (rated ~4.4/10). This is normal — pylint runs but reports style/convention issues.

### Gotchas

- `main.py` executes `r.login()` and `scan_stocks()` at **module import time** (top-level). You cannot import `main` without triggering the login flow.
- `config.py` is gitignored. Always create it from `config.py.sample` before running.
- The `~/.local/bin` directory (where pip installs scripts like `pylint`) may not be on `PATH` by default. Use `export PATH="$HOME/.local/bin:$PATH"` if needed.
- No automated test suite exists in this repo. Pylint is the only automated check.
