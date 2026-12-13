# Architecture
Android (Compose, CameraX, Room, WorkManager, Media3) → HTTPS FastAPI → PostgreSQL / private object storage / durable worker → CV → OCR → correction → segmentation → TTS → FFmpeg → audio storage.

## Boundaries
Android owns offline drafts, basic crop/blur checks, downloads and playback. Backend owns authorization, conversion orchestration and cloud metadata. Worker runs separately from HTTP server; persist job state in PostgreSQL initially, claim jobs atomically with leases, heartbeat and bounded retries. Use a queue interface to permit SQS later. Do not use in-process background tasks for durable conversions.

## Providers
Auth verifier (Supabase JWT initially; validate signature, issuer, audience, expiry); object store (private Supabase buckets, short-lived signed URLs); repository (standard PostgreSQL); OCR, correction, language detector and TTS interfaces with versioned outputs. AWS migration requires auth identity mapping, object transfer, database migration and verification; not automatic.

## AI candidates
OpenCV preprocessing; PaddleOCR English, benchmark Tamil PaddleOCR/Tesseract; conservative rules plus suitable ByT5 correction checkpoint (base model insufficient); spaCy English and Indic NLP tools Tamil; Kokoro English, evaluate IndicF5/Indic-TTS Tamil. Detect language after OCR/script sampling, allow override. Preserve mixed-script text; warn if unsupported. Verify checkpoints, licenses, hardware compatibility and voice rights before release. No fine-tuning required unless benchmarks justify it.

## Processing
Upload ordered pages → extract raw text and confidence → conservative correction → user review → synthesize approved revision in sentence-aware segments → encode WAV intermediates to mono AAC/M4A (benchmark 64–96 kbps) → publish completed section atomically. Cache segment outputs within owner scope keyed by text/model/voice/settings version. Retry failed segments. Progressive playback only for completed playable units; no fake streaming of incomplete files. Clean temporary files and orphan uploads using retention policy. Replacement retains old audio until new audio ready and explicit confirmation.

## Deployment
Local RTX 3050 laptop for development, Supabase for cloud services. Dockerize API and worker separately; benchmark CPU/GPU and memory. Production host undecided. HTTPS required outside controlled debug LAN; debug cleartext exceptions must not ship. Monitor latency, queue depth, storage and errors without logging book text. Set quotas and budget controls before public beta.
