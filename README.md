# draft

Small draft projects built by Muse for Salah, uploaded here on request.

## How this repo is organized

- One folder per project, named in kebab-case: `<project-name>/`
- Each project folder is self-contained — its files, plus a short `README.md` inside the folder explaining what it is and how to open/run it
- Nothing here is production. If a draft grows up, it moves to its own repo.
- **Noindex:** every page here stays out of search results — root `robots.txt` blocks all crawlers, `_headers` sends `X-Robots-Tag: noindex, nofollow` on every response, and each HTML file also carries a `<meta name="robots" content="noindex, nofollow">` tag.

## Projects

| Project | Description | Added |
|---|---|---|
| [shoulder](shoulder/) | Shoulder & Adhesive Capsulitis Physiotherapy Guide — interactive animated routine. Live at draft.borealdream.ca/shoulder — note: its Cloudflare Worker deploys the `shoulder/` folder as site root (see its README) | 2026-12-08 |

## How to use a draft

Open the project folder, read its `README.md`, and follow the instructions there. Most drafts are single-file HTML apps — just open the `.html` file in a browser.
