# Instructions for Codex
Read PRD.md, ARCHITECTURE.md, DESIGN_SYSTEM.md, DATABASE.md, API.md, ROADMAP.md and TESTING.md before changes. PRD governs product scope; ask before changing confirmed requirements. Implement one roadmap milestone at a time. Report changed files, tests actually run, failures and remaining work; never claim unrun tests passed.

## Engineering rules
Kotlin/Compose Android; Python/FastAPI backend; Room and PostgreSQL; Supabase initially. Keep AI engines, storage, auth and job queue behind interfaces. Use standard SQL migrations, Docker and environment configuration. No secrets in source, logs or APK; service-role keys server-only. Pin compatible dependencies after testing. Never expose private files publicly. Enforce authorization and quotas server-side. Preserve raw OCR, user edits, drafts and playback progress. Never silently rewrite text. No destructive replacement before new audio is ready and user confirms. Make retries idempotent. Use real progress, not fabricated percentages.

## Workflow
Inspect repository first. Propose a small implementation plan and acceptance tests. Implement and test that milestone only. Use fixtures and fake providers in tests, clearly label demo data; never present stubs as production functionality. Update documentation when contracts change. Do not provision paid services, deploy publicly or commit credentials without approval. Flag license, cost and quality blockers. Do not expand scope or add dependencies without rationale.
