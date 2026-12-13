# Narrify — Product requirements
Version 0.1 | Planning baseline

## Purpose
Turn pages into voices. Enable people to listen to physical books while travelling or working. Prioritize faithful text, natural narration and effortless use over feature count.

## V1 scope
Native Android; English and Tamil book conversion (Tamil release gated on quality). English interface initially, translation-ready. Scan or import PDF, select up to 10 pages per conversion, preview/reorder/crop/delete/rescan, save drafts offline, extract text online, review uncertain words and undo corrections, choose and preview voice, generate audio in background, stream/download, resume playback, manage private library and synchronize account data. Support guest local drafts; require sign-in for cloud conversion. Provide light/dark/system themes and accessible controls.

## Journey
Home → Scan pages or choose PDF → review pages → read pages online → optional text review (prominent warning for uncertain text) → choose voice → create audio → listen. Save drafts automatically. Keep book title, author, cover and preferred voice for subsequent sections. A section is not necessarily a chapter. Offer next section after listening; suggest replacement, never delete without explicit confirmation and successful new conversion. Retaining old sections is subject to configurable quota; do not promise unlimited storage.

## Acceptance requirements
- Enforce 1–10 pages server-side and client-side; PDF page selection counts toward limit. Reject excess without losing draft.
- Offline capture and downloaded playback work in airplane mode. Online conversion clearly indicates connectivity needs.
- Preserve original OCR and edited text separately; no paraphrasing or silent uncertain edits.
- Jobs survive app closure; show real stage/progress, retry without rescanning and prevent duplicate submissions.
- Playback supports background/lock screen, seek, speed, rewind/forward and saved position.
- Private by default; deletion and account deletion available; no training on user content without consent.
- Accessible to nontechnical users; no required tutorial or empty future tabs.

## Out of scope
Public/community library, whole-book batch conversion, translation, summaries, Q&A, character voices, recommendations and fully offline AI conversion. Future sharing only for authorized/public-domain content; personal conversion subject to applicable law.

## Success measures
CER/WER before and after correction, human narration ratings, conversion latency, failure recovery, download reliability and usability task completion. Numeric release targets are provisional in TESTING.md; revise using pilot evidence.
