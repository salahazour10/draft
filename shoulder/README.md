# shoulder

Shoulder & Adhesive Capsulitis Physiotherapy Guide — interactive animated routine (Parts I, II & III), single-file HTML app.

- **Live path:** https://draft.borealdream.ca/shoulder
- **File:** `shoulder/index.html` (inside this folder) — open it in any browser; no build step. Uses Tailwind + Inter from CDN, so it needs an internet connection.
- Uploaded 2026-12-08 from Salah's `shoulder_therapy.html`, renamed to `shoulder`.
- **Deployment layout (restructured 2026-12-08, Salah's choice):** the Cloudflare Worker deploys THIS folder (`shoulder/`) as its site root, so:
  - The guide lives at `shoulder/index.html` here, which serves at `/shoulder` on the site
  - There is deliberately NO `index.html` at the deployed root, so https://draft.borealdream.ca/ returns an empty 404 (Salah's requirement — root check: `/` = 404, `/shoulder` = 200)
  - `_headers` + `robots.txt` live in this folder too (the deployed root) so the noindex rules actually apply; copies also exist at the repo root
