# Roadmap
Each milestone requires tests and a working demonstration before the next. No dates assumed.

| Phase | Deliverable / exit gate |
|---|---|
| 0 | Review planning documents; create Git repo |
| 1 | Android scaffold, theme, navigation, accessibility baseline; builds on emulator |
| 2 | Camera/PDF import, crop, reorder, offline drafts; enforce 10-page limit |
| 3 | Local FastAPI + worker; English OCR and review; benchmark CER/WER |
| 4 | English TTS, segment retries, AAC output; benchmark naturalness and latency |
| 5 | Media3 player, background playback, downloads, next-section replacement; airplane mode tests |
| 6 | Supabase auth, private storage, PostgreSQL migrations, sync; cross-user security tests |
| 7 | Tamil OCR/NLP/TTS and language override; independent quality gate |
| 8 | End-to-end accessibility, reliability, cost and security testing |
| 9 | Private beta hosting decision, deployment and monitoring; no public release until gates pass |
| 10 | College report, architecture diagrams, benchmarks, demo and presentation |

Use local fake providers only for early integration tests; clearly label them. Keep English usable while Tamil is evaluated. Future community features require separate scope and rights moderation.
