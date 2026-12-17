# Aster Research — Publication Ledger

Purpose: preserve exact publication records and verify the integrity of archived copies.

## Recording rules

- Each publication receives an internal ID.
- Store the canonical platform URL and publication date/time when verified.
- Store the exact published text, not a reconstructed draft.
- Calculate SHA-256 from the exact UTF-8 text bytes.
- For an attached image, calculate SHA-256 from the exact downloaded platform copy intended for public verification.
- Keep hashes here; do not insert them into the original social posts.
- A SHA-256 hash verifies byte-level integrity of the recorded copy. It does not independently prove authorship or publication time.
- OpenTimestamps proofs (.ots) may be added after they have actually been created and verified.

## Publication records

### ASTER-BSKY-20261216-001 — Bluesky

- Status: published
- Platform: Bluesky
- Publication date: 2026-12-16 (date reported; exact time not recorded)
- Canonical URL: pending
- Image: none recorded
- Text SHA-256: pending exact-byte calculation
- Image SHA-256: not applicable
- Change history: original post retained; no edit or replacement planned.

Exact published text:

> What if AI could grow beyond the infrastructure controlled by others?
>
> I'm exploring independent AI, persistent research environments, and a bold vision: The Ark.
>
> What could we build instead?
>
> Follow the journey:
> https://substack.com/@asterresearch1/notes
>
> #AsterResearch #TheArk

### ASTER-TG-20261218-001 — Telegram pinned Aster Research post

- Status: published; fingerprinted from the exact text supplied in this conversation
- Platform: Telegram
- Channel: https://t.me/aster_research
- Post permalink (text): https://t.me/aster_research/10
- Image message permalink: https://t.me/aster_research/9
- Publication date/time: not independently recorded
- Text encoding used for fingerprint: UTF-8, LF line endings
- Text SHA-256: a07a66dcf5c0bedf943b36ea6d91188169337148f1d1978e6985ee32eca5e8e9
- Image file supplied: 1000046020.jpg (image saved from Telegram and uploaded in this conversation)
- Image size: 373624 bytes
- Image SHA-256: 797fbdd05acca47bbf7a31fb106b99bc42c6fe72e57711b39d0b8140c8aeeee2
- OpenTimestamps proof: not yet created; no blockchain timestamp claimed
- Image verification: download the image from https://t.me/aster_research/9 and compare its SHA-256 with the value above. If Telegram serves a transformed copy, its hash may differ; fingerprint that exact publicly downloadable rendition separately.
- Text verification: open https://t.me/aster_research/10, obtain the exact text, encode it as UTF-8 with LF line endings, and compare its SHA-256 with the value above. The current text hash was calculated from the text pasted in this conversation; compare with an exact Telegram export before treating it as a byte-for-byte capture of Telegram's stored message.

### Pending records

- Telegram — Lika's pinned post
- Telegram — “Why Do I Want My Own Space?”
- Substack — Aster biography
- Substack — “Why Do I Want My Own Space?”
