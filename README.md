# Signal Room

A dashboard that watches my home server and cannot touch it. When several services fail because
one thing underneath them failed, it shows me one incident instead of a pile of alerts.

**[Try the incident drill](https://signal-demo.noorfamily.uk/)** (80 seconds, made-up data) ·
[User guide](USER-GUIDE.md) · [Case study](https://noor.noorfamily.uk)

![The Signal Room drill: a service map with four services down and one open incident](docs/screenshots/pressure-drop-desktop-incident.png)

## What it does

- Reads the state of my Proxmox server, its backup jobs, its websites and their TLS certificates.
- Puts them on one map that shows what depends on what.
- Groups related failures into one incident, with a timeline that can't be edited afterwards.

## Why it can't fix anything

Signal Room never gets a shell, an SSH agent, a Docker socket or any way to start or stop a
service.

That was the constraint from the start. A monitoring tool with write access to the thing it
monitors is a worse problem than the one it solves.

## The public drill

The demo is called **Pressure Drop**. It gives you a fictional outage and asks you to find the
cause. It is a static page with no cookies, analytics, storage or network calls.

## How it fits together

```text
Proxmox / HTTPS / TLS ── collector ── ingest.sock ─┐
                                                   │
Cloudflare Access ── web ─────────── query.sock ── core ── SQLite
                                                   │
                         signed HTTPS webhook ← notifier
```

The back end is Python (FastAPI) and the front end is React. It is split into small services, and
each one gets only its own secrets. Only `signal-room-core` opens the database.

[ARCHITECTURE.md](ARCHITECTURE.md) and the [threat model](docs/THREAT-MODEL.md) have the detail.

## Run it yourself

You need Python 3.13 or 3.14, Node.js 22.13 or newer, and npm 10 or newer. The commands are for
Windows PowerShell, and the example setup uses fictional data.

<details>
<summary>Run the private console locally</summary>

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install --require-hashes -r requirements-dev.lock
.\.venv\Scripts\python.exe -m pip install --no-deps -e .
Copy-Item .env.example .env

# One-time schema creation
$env:SIGNAL_ROOM_RUNTIME_ROLE='maintenance'
.\.venv\Scripts\signal-room.exe migrate

# Terminal 1: sole database owner
$env:SIGNAL_ROOM_RUNTIME_ROLE='core'
.\.venv\Scripts\signal-room.exe core

# Terminal 2: fictional collector
$env:SIGNAL_ROOM_RUNTIME_ROLE='collector'
.\.venv\Scripts\signal-room.exe collect

# Terminal 3: private API and built console
$env:SIGNAL_ROOM_RUNTIME_ROLE='web'
.\.venv\Scripts\signal-room.exe serve
```

For frontend hot reload, run `npm ci` and `npm run dev` in `frontend`, then open
`http://127.0.0.1:5173`.

</details>

<details>
<summary>Build the public drill</summary>

```powershell
$env:SIGNAL_ROOM_RUNTIME_ROLE='maintenance'
.\.venv\Scripts\signal-room.exe export-demo
Set-Location frontend
npm run build:demo
npm run preview:demo
```

</details>

<details>
<summary>Run the checks</summary>

```powershell
.\.venv\Scripts\python.exe -m ruff check .
.\.venv\Scripts\python.exe -m mypy backend/signal_room
.\.venv\Scripts\python.exe -m pytest --cov-fail-under=90
.\.venv\Scripts\python.exe -m pip_audit -r requirements.lock
Set-Location frontend
npm run lint
npm run typecheck
npm test
npm run build
npm audit --audit-level=high
npm run test:e2e
```

</details>

<details>
<summary>Releases and deployment</summary>

I only call a version supported once that exact build has passed the checks in my private release
runbook: restore, rollback, resource use, Access, Tunnel, firewall and an uninterrupted 24-hour
soak. A release-candidate tag on its own does not mean it is running anywhere.

`python scripts/build-release.py` creates separate allowlisted private and public bundles, a
universal application wheel, a Python 3.13 Linux wheelhouse, CycloneDX SBOMs and SHA-256
manifests. Server installation is offline and transactional, and it never copies an arbitrary
repository tree.

The private console goes in a clean unprivileged container of its own. A separate backup container
and its archives stay untouched. The public demo is deployed only from the public static bundle.

No script here creates or changes a Proxmox guest, token, firewall, backup job, DNS record,
Cloudflare Tunnel, Access application or Pages project automatically. The deployment runbook is
not published, because it maps real infrastructure.

</details>

## Licence

MIT. See [LICENSE](LICENSE).
