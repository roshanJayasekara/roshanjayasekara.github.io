# roshanjayasekara.github.io

Personal portfolio site for Roshan Jayasekara — a single self-contained `index.html` (no build step, no dependencies).

## Host it on GitHub Pages

Your GitHub username is `roshanJayasekara`, so a repo named `roshanjayasekara.github.io` publishes automatically at https://roshanjayasekara.github.io/.

**If that repo already exists** (it does — the old portfolio is live there): replace its `index.html` with this one. Easiest via the web UI: open the repo on github.com → click `index.html` → pencil icon (edit) → paste this file's contents → Commit changes. Live in a minute or two.

**If starting fresh:**

1. On github.com: New repository → name it exactly `roshanjayasekara.github.io` → Public → Create.
2. Upload `index.html` from this folder (Add file → Upload files → Commit).
3. If the site doesn't appear within a few minutes: repo Settings → Pages → Source: "Deploy from a branch", Branch: `main`, folder `/ (root)` → Save.

Or from a terminal in this folder:

```
git init
git add index.html README.md
git commit -m "New portfolio"
git branch -M main
git remote add origin https://github.com/roshanJayasekara/roshanjayasekara.github.io.git
git push -u origin main --force
```

(`--force` only because it replaces the old site's history; drop it for a brand-new repo.)

## After publishing — to do

- The four "view code" project links point at the GitHub profile. Swap each for the project's real repo URL, or remove the link if the code isn't public.
- Check the live page once on your phone.
- The page deliberately shows email/LinkedIn/GitHub but **no phone number** (the old site exposed it to scrapers).

## Editing

Everything is in `index.html` — plain HTML and CSS, commented sections: hero (with the clickable star-schema SVG), skills, experience, projects, credentials, footer. Fonts load from Google Fonts (Space Grotesk, Inter, IBM Plex Mono).
