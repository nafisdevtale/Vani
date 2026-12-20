# Vani (वाणी) — Connected Doctor & Patient Experience

Vani is a multi-application healthcare workflow prototype that connects a doctor-facing console, a patient-facing progressive web app, and a local API. It explores clearer clinical communication, multilingual patient guidance, voice-assisted interaction, and continuity between a consultation and the patient's follow-up experience.

The repository is a **pnpm + Turborepo monorepo**. The local development runner starts the API, doctor console, and patient app together.

## Applications

| Surface | Purpose | Local development |
|---|---|---|
| **Doctor console** | Outpatient queue, walk-in intake, browser voice dictation with waveform feedback, allergy/ambiguity cross-checks, printable prescription workflow, and patient-session handoff | http://localhost:3000 |
| **Patient companion** | Responsive PWA with Marathi, Hindi and English experiences, browser voice/TTS, teach-back confirmation, and calendar reminders | http://localhost:5173 |
| **API** | Shared session and application services used by the two interfaces | http://localhost:8787 |

The interfaces share a common design system and a local Doctor ↔ Patient session bridge. The patient app's `?demo=1` reviewer mode is intended for demonstrations, not real patient workflows.

## Architecture

```text
                 ┌──────────────────────┐
                 │    Doctor Console    │
                 │       :3000          │
                 └──────────┬───────────┘
                            │
                            │
                 ┌──────────▼───────────┐
                 │      Vani API        │
                 │       :8787          │
                 └──────────▲───────────┘
                            │
                 ┌──────────┴───────────┐
                 │   Patient Companion  │
                 │       :5173          │
                 └──────────────────────┘
```

The local development runner starts all three services. Docker Compose uses a separate port mapping: Patient on `:3000`, Doctor on `:3001`, and API on `:8787`.

## Technology

- **Web applications:** Next.js 15, React 19, TypeScript
- **UI:** Tailwind CSS v4, Framer Motion
- **Monorepo:** pnpm workspaces, Turborepo
- **Testing:** Vitest and Playwright
- **Runtime:** Node.js 22
- **Voice:** Browser speech capabilities and audio analysis APIs

## Run locally

Requirements: **Node.js 22** and **pnpm 10.34.9** (the package manager version declared in the root manifest).

```bash
git clone https://github.com/nafisdevtale/Vani.git
cd Vani

corepack enable
pnpm install
pnpm dev
```

Open the local services:

- Doctor console: http://localhost:3000
- Patient companion: http://localhost:5173
- API health endpoint: http://localhost:8787/v1/health

To run a surface separately:

```bash
pnpm dev:doctor
pnpm dev:patient
pnpm dev:api
```

## Run with Docker Compose

```bash
docker compose up --build -d
```

- Patient companion: http://localhost:3000
- Doctor console: http://localhost:3001
- API: http://localhost:8787

Stop the stack with:

```bash
docker compose down
```

## Quality checks

The root package exposes the following project checks:

```bash
pnpm typecheck
pnpm lint
pnpm test
pnpm build
pnpm contract:check
pnpm size:check
```

For browser end-to-end tests, see the Playwright configuration and the scripts declared in the root `package.json`.

## Responsible use and limitations

**Vani is a software prototype, not a certified medical device or a substitute for clinical judgement.** It must not be used to diagnose conditions, independently determine treatment, or make medication decisions. Allergy and ambiguity checks are workflow support and do not guarantee that a prescription is safe or complete. A qualified clinician must review all clinical information and decisions.

- Do not enter real patient information, prescriptions, or other sensitive health data into an unapproved development or demonstration deployment.
- Demo and reviewer flows are for controlled evaluation only.
- Browser speech recognition, text-to-speech, and audio behaviour can vary by browser, operating system, microphone permissions, and language support.
- Calendar reminders are convenience features; they do not verify that a medication was taken.
- A local Doctor ↔ Patient session bridge is not evidence of production-grade identity, access-control, audit, or clinical-data compliance.

Before any real-world clinical deployment, the system requires a formal security and privacy review, validated clinical workflows, access-control and audit hardening, operational monitoring, and applicable regulatory and institutional approvals.

## Repository structure

```text
backend/       API and worker packages
frontend/      Doctor and patient applications
docs/          Project and engineering documentation
docker/        Docker build definitions
scripts/       Local development, verification and maintenance scripts
tests/         Automated test suites
```

See the repository's `docs/` directory for deeper technical and product documentation.
