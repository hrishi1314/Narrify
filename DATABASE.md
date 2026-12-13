# Data model (proposed logical schema)
Use UUID identifiers, UTC timestamps, foreign keys, version columns and migrations. All private records owner-scoped; index owner_id and job status/lease expiry.

| Table | Key fields |
|---|---|
| profiles | id, auth_subject unique, preferences, created_at |
| books | id, owner_id, title, author, cover_key, language, preferred_voice |
| sections | id, book_id, owner_id, ordinal, status, active_audio_id, replaces_section_id |
| pages | id, section_id, owner_id, ordinal, image_key, checksum |
| text_revisions | id, section_id, owner_id, raw_text, corrected_text, approved_text, confidence_metadata, version |
| audio_versions | id, section_id, owner_id, revision_id, voice_id, model_version, object_key, duration_ms, status |
| audio_segments | id, audio_version_id, ordinal, cache_key, status, object_key, duration_ms |
| jobs | id, owner_id, section_id, type, status, stage, completed_units, total_units, attempts, lease_until, idempotency_key, error_code |
| playback_progress | owner_id, audio_version_id, position_ms, version, updated_at |

Unique constraints on page/segment ordinals per parent and owner/idempotency key. Enforce ownership consistency across foreign keys. Enable RLS on exposed tables; backend service credentials bypass RLS so explicitly authorize every request. Private storage paths owner-scoped; signed URLs expire. Do not store binary audio in SQL.

## Room
Local books, sections, pages (local URI), drafts, audio download records, progress, preferences and sync outbox. Local files app-private. Guest drafts migrate to authenticated owner only with explicit action. Sync uses stable UUIDs, idempotent mutations, server versions and tombstones; conflict on edited text prompts review, playback uses latest explicit listening update (not maximum position). Preserve unsynced changes. Account switch isolates local data. Deletion removes related objects via durable cleanup jobs and propagates tombstones. Retention/quota values pending validation.
