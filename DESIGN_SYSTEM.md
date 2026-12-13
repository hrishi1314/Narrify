# Design system
Modern premium × warm literary. Tagline: Turn pages into voices.

| Token | Light | Dark |
|---|---|---|
| Background | #F8F5EF | #121110 |
| Surface | #FFFFFF | #211F1D |
| Accent | #B86B48 | #E6A76A |
| Text | #25221F | #F5F1EA |
| Secondary | #6D665E | #B5ADA3 |
| Border | #E5DED5 | #36322E |

Palette provisional: validate contrast; darken light-mode accent for small text/buttons as needed. Manrope UI, Lora editorial headings, Tamil-capable fallback (e.g. Noto Sans Tamil); verify font licenses. Material 3 customized, 8dp spacing grid, restrained animation. Logo concept: book into waveform.

## Screens
Home: continue listening, scan, choose PDF, recent books. Bottom navigation Home / Scan / Library / You; mini-player above navigation only when active. Scanner: capture, flash, guidance, page count, thumbnails, crop and reorder with accessible alternatives. Review: book metadata, extracted text, uncertain words, undo, voice preview and generate. Progress: actual stages, retry, continue in background. Library: all/downloads/drafts, search, clear empty states. Player: cover, section title, seek, 15s rewind/30s forward, speed, download, next section. Profile: account, theme, storage, privacy and deletion.

## Accessibility
48dp minimum targets, scalable text without clipping, TalkBack labels and focus order, contrast target WCAG AA, no color-only status, reduced motion, no gesture-only action. Plain language: “Read pages”, “Creating your audio”, “No internet connection”. Keep primary action obvious. Test with nontechnical users and screen reader. Tamil text rendering and wrapping must be verified.
