# Astro Vital

Astro Vital is an offline crew health monitoring prototype built for the 2026 NASA Space Apps Challenge. The demo combines a crew check-in with two mission replays and shows where each reading came from.

![Astro Vital dashboard showing the synthetic crew replay at 09:01, with the sleep log and reaction-time readings](docs/screenshots/crew-replay.webp)

## Try the demo

- **Crew sleep and vigilance** uses a bundled synthetic fixture with an optional reaction-time task. Start here for a demo that needs no data download.
- **RadLab radiation replay** uses historical detector readings when the pinned archive passes verification. The app shows a fixture preview while that archive is missing.
- **Daily check-in** accepts manually entered observations and displays them separately from replay data.

The demo labels provenance as `REAL_HISTORICAL`, `SYNTHETIC`, or `LIVE_MEASURED`. It runs on loopback, keeps the observations on the local machine, and is a challenge prototype.

## Run locally

Install Python 3.11+ and Node.js 20+. Run the commands from the repository root.

### macOS and Linux

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r backend/requirements.txt
npm --prefix frontend ci
npm --prefix frontend run build
.venv/bin/python run.py --no-build
```

### Windows PowerShell

```powershell
py -3 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r backend\requirements.txt
npm.cmd --prefix frontend ci
npm.cmd --prefix frontend run build
.\.venv\Scripts\python.exe run.py --no-build
```

Open `http://127.0.0.1:8000`. FastAPI serves both the API and the built React front end. Use `--build` to force a rebuild or `--check-archive` to check whether the historical data can run. The [manual acceptance checklist](acceptance/manual-checklist.md) covers the offline browser rehearsal after the front end is built.

## Verify changes

Run the Python commands using the virtual environment's interpreter.

| Command | Checks |
|---|---|
| `python -m pytest tests -q` | Backend, replay, launcher, and persistence |
| `npm --prefix frontend test` | Front-end tests |
| `npm --prefix frontend run build` | Type checking and production bundle |
| `python tests/e2e/test_e2e.py` | Combined runtime gates, including separate reporting for a missing RadLab archive |

## Project references

- [Replay and API contract](contracts/v1.md) describes the deterministic engine, observation types, and replay behavior.
- [Demo rules](rules/demo-v1.json) and the [crew fixture](fixtures/crew/sleep-vigilance.json) define the bundled replay.
- [RadLab archive handoff](release/archive-handoff.md) covers the historical data prerequisite.
- [Product brief](PRODUCT.md) and [design notes](DESIGN.md) describe the original concept.
- [Contributing](CONTRIBUTING.md) explains the team's workflow.

The challenge brief and imagery come from NASA Space Apps Challenge 2026. Built by the Astro Vital team.
