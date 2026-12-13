# Testing and release gates
Proposed targets below are engineering starting points, not measured results. Revise after baseline tests with user approval.

## AI evaluation
Use licensed/public-domain or consented English and Tamil pages with manually verified transcription. Include clean, curved, shadowed, tilted, dense and mixed-script samples. Separate tuning and test sets. Report CER = character edit distance/reference characters; WER similarly for words. Normalize Unicode consistently (Tamil NFC); document tokenization. Compare raw OCR and corrected text, count introduced errors. Initial clean-page WER target ≤5% per language; correction must not worsen aggregate WER or silently change meaning. Report difficult-page results separately. Human listeners rate naturalness and intelligibility 1–5; initial mean target ≥4 per language, with native Tamil reviewers. Record model versions, hardware, latency, memory and real-time factor. No invented results.

## Functional acceptance
- 1 and 10 pages succeed; 11 rejected without data loss; PDF selection obeys limit.
- Offline draft survives process death/reboot; retry upload and conversion after network loss.
- Raw text preserved, uncertain corrections reviewable, approved revision used for speech.
- Worker crash recovers lease; duplicate request does not create duplicate job/audio.
- Failed replacement leaves old audio intact; successful replacement requires consent.
- Download survives interruption; airplane-mode playback, seek, speed, background and lock screen work.
- Sync handles offline edits, account switching, deletion and playback conflicts.
- User A cannot read/write user B resources or objects; expired URLs and tokens rejected.
- TalkBack, 200% font scaling, contrast, touch targets, Tamil rendering, reduced motion tested.
- Nontechnical pilot users complete scan-to-listen without assistance; proposed target 4/5 participants.

## Tooling
Android unit and instrumentation/Compose tests; Python pytest with provider fakes and integration tests against test database; manual real-device tests on low/mid-range hardware. CI runs lint/build/tests. Track actual test outcomes and known defects. Release blocked by data loss, privacy breach, broken core flow or failed language quality gate. Hosting cost and storage quotas must be measured before public beta.
