# Narrify
Turn pages into voices.

AI-powered Android book-to-audio application and CSE AI/ML college project. English and Tamil target languages; hybrid offline scanning/listening and online conversion; 10 pages per section. Quality over quantity.

## Status
Planning only. No application code, trained checkpoints, cloud project or benchmark results exist in this package.

## Proposed repository
```
Narrify/
  AGENTS.md
  PRD.md
  ARCHITECTURE.md
  DESIGN_SYSTEM.md
  DATABASE.md
  API.md
  ROADMAP.md
  TESTING.md
  README.md
  android/       # future Android project
  backend/       # future FastAPI and worker
  infra/         # future Docker and migrations
  tests/         # future fixtures and integration tests
```

## Getting started
Extract package to a new folder, open it in Codex and initialize Git. Phase 1 will establish exact SDK/JDK/Python versions, dependency locks and build commands after compatibility checks. Install Android Studio and Android SDK, Git, Python and Docker as needed. Do not create paid cloud resources yet. Use environment variables and an example env file with placeholders; ignore real credentials and local book/audio data.

## First Codex prompt
Read AGENTS.md and all planning documents. Inspect the repository and report prerequisites and any conflicting requirements. Implement only Phase 1 from ROADMAP.md: native Kotlin Jetpack Compose scaffold, accessible theme, navigation and clearly labeled UI placeholders. Do not implement AI or cloud integration yet. Run available build and tests, report actual results and blockers, and stop for review before Phase 2.

## Open decisions
Exact model checkpoints/licenses, Tamil quality, production hosting, storage/retention quotas, supported Android versions and dependency versions require validation. Guest sign-in boundary, English-first interface and numeric test targets are proposed defaults. Name/trademark availability not checked.
