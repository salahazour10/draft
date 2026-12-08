# shoulder

Shoulder & Adhesive Capsulitis Physiotherapy Guide — interactive animated routine (Parts I, II & III), single-file HTML app.

- **Live path:** https://draft.borealdream.ca/shoulder
- **File:** `index.html` — open it in any browser; no build step. Uses Tailwind + Inter from CDN, so it needs an internet connection.
- Uploaded 2026-12-08 from Salah's `shoulder_therapy.html`, renamed to `shoulder`.
- **Deployment layout (restructured 2026-12-08, Salah's choice):** the Cloudflare Worker deploys THIS folder (`shoulder/`) as its site root, so:
  - `index.html` serves at the site root `/`
  - `shoulder/index.html` is an identical copy that serves at `/shoulder` — keep both copies in sync on every edit (Muse does this when pushing)
  - `_headers` + `robots.txt` live in this folder too (the deployed root) so the noindex rules actually apply; copies also exist at the repo root
