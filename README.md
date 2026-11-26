# Job Copilot

A local-first, single-user job search workspace. Import jobs, rank them against your criteria, tailor materials against a source résumé, and track applications and follow-ups. **Status: MVP.** The web workspace requires a local account.

[中文文档](README.zh-CN.md) · [Deployment](docs/deployment.md)

![Authenticated Job Copilot dashboard captured locally with an empty database](docs/screenshots/local-dashboard.png)

[Local sign-in screen](docs/screenshots/local-login.png)

## Run the web workspace without a model key

Use Python 3.12 and Node.js 22.13 or later.

```bash
git clone https://github.com/Lcc-CL/job-copilot.git
cd job-copilot
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
cp config/config.example.toml config/config.toml
(cd frontend && npm ci && npm run build)
export PYTHONPATH=src LLM_MODE=dry-run
python -m job_copilot web reset-password --username demo
python -m job_copilot web serve --host 127.0.0.1 --port 8000
```

Open <http://127.0.0.1:8000/login>. The reset command prompts for a password. A clean workspace has zero jobs and applications. Use your own local import files to exercise ranking and tracking. See [the Chinese CLI guide](README.zh-CN.md) for the local embedding model, data import, and the evaluation workflow.

## Architecture

```mermaid
flowchart LR
    Import[Local job export] --> CLI[Python import, matching and scoring]
    CLI --> DB[(SQLite by default)]
    UI[React application dashboard] --> API[FastAPI with session authentication]
    API --> DB
    API --> Runtime[Server-side dry-run, fake or live generation]
    CLI --> Runtime
    Runtime -. Live requests only .-> LLM[Configured model service]
```

- Local SQLite keeps setup small. The web deployment also supports PostgreSQL.
- The server selects the LLM runtime mode. Live requests use the configured OpenAI-compatible service and can send selected résumé and job text to that provider.
- Résumé versions show generation provenance and move through draft, reviewed and used states. Submission remains a manual decision.

## Verification and limits

- Readiness check on 2026-11-26: 90 Python tests and 18 frontend tests passed. The production frontend built, the local login and health routes returned HTTP 200, and the anonymous jobs API returned HTTP 401. Browser sign-in reached the real empty dashboard.
- The CLI has a human-labelled ranking evaluation command. This readiness check did not run a ranking benchmark or a paid model.
- The MVP is single-user. The CLI inbox, interview and decision workflows remain unimplemented. Browser-based job collection and live model calls were outside this verification.
- Keep real résumés, account credentials and application exports in local ignored paths.

Methods adapted from [career-ops](https://github.com/santifer/career-ops). [MIT License](LICENSE).
