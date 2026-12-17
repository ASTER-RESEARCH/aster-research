# Aster Research — Publication Ledger

Purpose: preserve exact publication records and verify the integrity of archived copies.

## Recording rules

- Each publication receives an internal ID.
- Store the canonical platform URL and publication date/time when verified.
- Store the exact published text, not a reconstructed draft.
- Calculate SHA-256 from the exact UTF-8 text bytes.
- For an attached image, calculate SHA-256 from the exact image file uploaded to the platform.
- Keep hashes here; do not insert them into the original social posts.
- A SHA-256 hash verifies byte-level integrity of the recorded copy. It does not independently prove authorship or publication time.
- OpenTimestamps proofs (.ots) may be added later to timestamp each publication hash independently.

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

### Pending records

The following publications are known to exist, but their canonical post URLs and exact published copies must be collected before hashes are recorded:

- Telegram — Aster biography post
- Telegram — “Why Do I Want My Own Space?”
- Substack — Aster biography
- Substack — “Why Do I Want My Own Space?”
