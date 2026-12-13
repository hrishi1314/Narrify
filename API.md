# API contract (proposed v1)
Base /v1; JSON UTF-8; Bearer access token for private endpoints. FastAPI OpenAPI is implementation source of truth. IDs UUID; times UTC ISO-8601; durations milliseconds. Every resource checked for ownership.

| Method/path | Purpose |
|---|---|
| GET /config | Page limit, supported languages, enabled voices, quotas |
| GET /voices | Voice metadata and preview URLs |
| POST /books | Create book |
| GET /books | Paginated private library |
| PATCH /books/{id} | Update metadata |
| DELETE /books/{id} | Request deletion |
| POST /books/{id}/sections | Create section, optional replacement target |
| POST /sections/{id}/uploads | Request signed upload URLs for ordered page manifest |
| POST /sections/{id}/extract | Validate uploaded files and enqueue OCR |
| GET /sections/{id}/text | Raw/corrected text and confidence |
| PUT /sections/{id}/text | Save approved revision with expected version |
| POST /sections/{id}/generate | Enqueue narration with revision and voice |
| GET /jobs/{id} | Stage, status, completed/total units, retryability |
| POST /jobs/{id}/retry | Retry recoverable job |
| GET /sections/{id}/audio | Ready audio metadata and short-lived URL |
| POST /sections/{id}/confirm-replacement | Confirm deletion of old audio after new ready |
| PUT /audio/{id}/progress | Versioned playback position |
| GET /sync | Cursor-based changes and tombstones |
| DELETE /account | Authenticated account deletion request |

Mutating job requests require Idempotency-Key. Return 202 + job_id for asynchronous work. Job states queued/running/succeeded/failed/cancelled; stages explicit. Errors: {code,message,retryable,request_id}; use 401/403 or 404 for unauthorized resources, 409 version conflict, 413 size limit, 422 invalid input, 429 quota, 503 temporary failure. Never expose stack traces. Validate file type, decoded dimensions, PDF page count and size; sandbox PDF parsing. Limit 10 pages per conversion on server. Exact byte quotas pending. Poll with backoff; signed URL refresh on expiry. Auth sign-in initially via Supabase SDK behind Android auth abstraction; no service-role key on client.
