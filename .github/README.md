# calendar-webscraper [![Schedule to Calendar](https://github.com/hrmnfng/calendar-webscraper/actions/workflows/execute-script.yml/badge.svg?branch=main)](https://github.com/hrmnfng/calendar-webscraper/actions/workflows/execute-script.yml?query=branch%3Amain)

A Python script that fetches basketball schedules from the SSB WordPress JSON API (falling back to HTML scraping if the API is unavailable) and syncs them into Google Calendar — creating new events, updating reschedules, and patching stale fields automatically. The run exits non-zero if any calendar fails to sync, so the GitHub Actions badge and email notifications surface failures.

Runs daily at 6am AEST via GitHub Actions, and can also be triggered manually or run locally.

## Adding the created calendars to your personal calendar

See the [published calendar page](https://hrmnfng.github.io/calendar-webscraper/) for subscribe links for every available calendar (Google, Outlook, and ICS for Apple/other clients).

---

## Project structure

```
calendar-webscraper/
├── src/
│   ├── main.py                 # Entry point — orchestrates the full sync pipeline
│   ├── check_rollover.py       # Weekly season-rollover checker (rewrites stale config URLs)
│   ├── helpers/
│   │   ├── ascii_strings.py    # ASCII art banners used in log output
│   │   ├── config_loader.py    # Loads and validates calendar-configs/*.yaml files
│   │   ├── event_sync.py       # Pure functions: identity-based event matching and diffing
│   │   ├── html_parser.py      # BeautifulSoup HTML parsing (fallback source)
│   │   ├── models.py           # Game / ExistingEvent dataclasses
│   │   ├── rollover.py         # Season rollover detection for calendar configs
│   │   ├── site_builder.py     # Renders the public calendar-links page
│   │   └── sources.py          # Schedule sources: WordPress JSON API (primary) + HTML fallback
│   └── libs/
│       ├── google_cal_client.py # Google Calendar API client (OAuth2)
│       └── scraper_client.py    # HTTP client with retry — HTML and JSON fetching
├── calendar-configs/
│   ├── _config-template.yaml   # Template for adding new team calendars
│   └── config-*.yaml           # Active team configs (files ending .yaml.disable are ignored)
├── tests/                      # pytest unit tests (no network/credentials required)
├── pyproject.toml              # Project metadata and dependencies (uv)
└── .python-version             # Python version pin for uv and CI
```

---

## Running locally

### Prerequisites

- [pyenv-win](https://github.com/pyenv-win/pyenv-win) (or any Python 3.12+ install)
- [uv](https://docs.astral.sh/uv/) — install with `pip install uv` or via the [standalone installer](https://docs.astral.sh/uv/getting-started/installation/)

### Setup

```shell
# Install dependencies (creates .venv automatically)
uv sync

# Run the script
uv run python src/main.py
```

### Environment variables

The script loads a `.env` file from the project root automatically if one is present (values already set in the shell environment take precedence). Copy the block below into a `.env` file and fill in your values:

```dotenv
GCAL_CLIENT_ID=
GCAL_CLIENT_SECRET=
GCAL_REFRESH_TOKEN=
LOG_LEVEL=INFO
```

| Variable             | Description                                                                        |
| -------------------- | ---------------------------------------------------------------------------------- |
| `GCAL_CLIENT_ID`     | OAuth2 client ID from Google Cloud Console                                         |
| `GCAL_CLIENT_SECRET` | OAuth2 client secret                                                               |
| `GCAL_REFRESH_TOKEN` | Long-lived refresh token (see [Generating credentials](#generating-credentials))   |
| `LOG_LEVEL`          | Log verbosity — `MAJOR` (milestones only), `INFO`, or `DEBUG`. Defaults to `INFO`. |

<details>
<summary>Generating credentials</summary>

1. Clone this repository.
2. Create (or reuse) a project in the [Google Cloud Console](https://console.cloud.google.com/).
3. Navigate to **APIs & Services → Credentials** and click **CREATE CREDENTIALS → OAuth Client ID**.
   - Application type: **Desktop app**
4. Download the JSON file, rename it to `credentials.json`, and place it in the repository root.
5. Run the auth helper to generate your refresh token. It saves the generated
   credentials to `token.json` in the repository root; the file is ignored by
   Git and the helper does not print the secrets:
   ```shell
   uv run python src/libs/google_cal_client.py
   ```
   On Windows, restrict access to `token.json` with Windows file permissions;
   the helper's POSIX permission setting does not configure Windows ACLs.
6. Copy the `client_id`, `client_secret`, and `refresh_token` values from
   `token.json` into your `.env` file.
7. Delete `credentials.json` — it is no longer needed.

> **Note:** Refresh tokens for projects with publishing status `Testing` expire after 7 days.

</details>

> These credentials grant access to the Google account associated with your Cloud Console project — keep them secret.

---

## Running tests

```shell
uv run pytest
```

To include a coverage report:

```shell
uv run pytest --cov
```

---

## Adding a new team calendar

1. Copy `calendar-configs/_config-template.yaml` to `calendar-configs/config-<your-team>.yaml`.
2. Fill in the fields:

```yaml
name: My Team Name        # Must be unique across all your calendars
url: https://sydneysocialbasketball.com.au/team/<slug>/
color_id: 5               # Integer 1–11 (see colors.yaml for reference)
source: ssb-api           # Optional: "ssb-api" (default, JSON API with HTML fallback) or "ssb-html"
```

3. To temporarily disable a calendar without deleting it, rename the file to end in `.yaml.disable`.

> New calendars are made public automatically on the next sync run and appear
> on the [published calendar page](https://hrmnfng.github.io/calendar-webscraper/).

---

## Automation

- **Daily sync** (`execute-script.yml`, 6am AEST): syncs every active config to
  Google Calendar and, when fully successful, deploys the public
  [calendar links page](https://hrmnfng.github.io/calendar-webscraper/) to
  GitHub Pages. A failed run leaves the previously published page untouched.
- **Weekly season rollover** (`config-rollover.yml`, Monday 6am AEST): checks
  whether each team has a newer per-season page on the SSB site and, if so,
  opens (or refreshes) a single `chore/config-rollover` PR updating the
  affected `calendar-configs/*.yaml` URLs. Merge it to roll the calendar over
  to the new season; the calendar itself is reused, so subscribers keep working.

All workflow action dependencies are pinned in
[`workflows/actions.lock`](./workflows/actions.lock), including transitive
dependencies. After changing an action reference, regenerate the lockfile with
`gh actions-lock` (install the `github/gh-actions-lock` CLI extension if needed)
and verify it with `gh actions-lock --verify`. Do not edit the lockfile by hand.
