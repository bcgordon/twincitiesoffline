# twincitiesoffline.com

The site for Twin Cities Offline, a Month Offline cohort (offline.community, phones from dumb.co). It is not an Own Your Media project: don't use OYM branding or the OYM Brand Kit here.

- **Look:** it must look made by a person, not AI. That means no gradient washes, no stock templates and no over-polish. Small tilts and imperfections are welcome. Colors are Hearth's light mint look: pale mint page, mint panel and buttons, cream cards with a green left edge, deep blue accents (the "Mint look" block at the end of `site/styles.css`; switched Dec 3, 2026, BC's call). The design source is "A1" on the Twin Cities Offline design canvas.
- **Images:** none, except the small logos of the offline-friendly spots (BC's call, Dec 3 2026; pulled from each place's own site, stored in `site/files/logos/`). The typed note is set in type, not a scan.
- **Words:** BC writes the copy. `[Brackets]` mark text still to come. Fix typos only, unless asked.
- **How it's built:** text lives in `content/*.json`, edited through Pages CMS (`.pages.yml`), so keep those files and `.pages.yml` in step when adding a section; `template.html` holds the layout; `node build.js` writes `dist/`; Cloudflare Pages runs that on every push to `main`. Keep it dependency-free, and keep it free of trackers and third-party requests.
- **Coming soon:** `coming_soon` in `content/settings.json` blurs the page behind a sign for everyone. There is no team password any more (removed Dec 3, 2026, BC's call); the full page shows once `coming_soon` is off.
- **Readable:** text is big (body 20px) and the page has to work at phone width.
- **Changes arrive by pull request.** BC merges. Never push to `main`.
