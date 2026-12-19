# skAIle certification programs: curriculum dashboard

Password-protected curriculum dashboard for Skaile's weekend certifications (Performance to Growth and AI-first Video). It is hosted on GitHub Pages from a public repo, and the only page committed is the encrypted one.

Live at: https://pidge-skaile-ship-it.github.io/curriculum_certification_programs/

## What is in the repo

- `index.html`: the encrypted dashboard. Without the password it holds no readable text.
- `.nojekyll`: tells GitHub Pages to serve the page as it is.
- `README.md`: this file.

The build files (`build.py`, `src/`) are optional. The data and the unencrypted page are never committed.

## How the page is protected

The whole dashboard (page, data and scripts) is encrypted with AES-256-GCM. The key comes from the password through PBKDF2-SHA256 with 600,000 rounds. The browser decrypts it locally once the right password is typed. A viewer stays unlocked only in the browser tab they opened it in.

## Updating the dashboard

1. Get a new `index.html` built from the claude.ai dashboard.
2. In the repo, upload it over the old `index.html` and commit.
3. The site updates within a couple of minutes.

## Rebuilding it yourself

```bash
pip install cryptography
DASHBOARD_PASSWORD='...' python3 build.py   # never write the password into a file in this repo
# writes site/index.html; copy it to the top of the repo as index.html
```

`build.py` needs `data/*.json` (one file per dataset) and `data/page.html` (the dashboard page). Both come from the claude.ai dashboard and are kept local.

## Changing the password

Set a new `DASHBOARD_PASSWORD`, rebuild, and replace `index.html`. The link stays the same and the old password stops working.

## Adding future certifications

Each new certification dashboard can sit in its own folder in this repo, for example `/growth-v2/index.html`, which is served at `.../curriculum_certification_programs/growth-v2/`.
