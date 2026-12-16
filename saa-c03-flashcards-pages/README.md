# SAA-C03 Flashcards

Spaced-repetition flashcards for the AWS Certified Solutions Architect Associate (SAA-C03) exam. 735 cards across the four exam domains, with study modes, dashboard, history, and backup and restore.

## Files

| File | Purpose |
|---|---|
| index.html | The whole app (HTML, CSS, JavaScript, card deck) |
| manifest.webmanifest | Lets learners install the app to a phone or desktop |
| sw.js | Service worker that caches the app for offline use |
| icons/ | App icons (192, 512, maskable 512, Apple touch) |
| .nojekyll | Tells GitHub Pages to serve files as they are |

## Publish with GitHub Pages

1. On GitHub, create a new repository (for example `saa-c03-flashcards`). Public repos work on every plan. Pages on a private repo needs a paid plan, and the site is still public.
2. Upload everything in this folder to the root of the repo. Use Add file, then Upload files, and drag in the files and the `icons` folder. Include `.nojekyll`, which can be hidden in your file browser.
3. Open Settings, then Pages. Under Build and deployment, set Source to Deploy from a branch, choose `main` and `/ (root)`, and save.
4. Wait about a minute. The site appears at `https://<your-username>.github.io/<repo-name>/`.

## Updating the deck

1. Replace `index.html` with the new version.
2. In `sw.js`, change `VERSION` (for example `saa-c03-v2`). Without this, learners keep seeing the cached old deck.
3. Commit. Learners get the update the next time they open the app online. A banner tells them new cards are available, and they reload to get them.

## Share link and QR code

Settings has a Share this app panel with the link, a QR code, and install steps. The QR code is built for this address: `https://platformps.github.io/UCI-1043---AWS-Solutions-Architect-with-AI-Tools/saa-c03-flashcards-pages/`. If the address changes (repo rename or custom domain), the QR code is hidden until it is regenerated. The files `qr-code.png` and `qr-code.svg` are for lesson pages and facilitator guides.

## Reminders

- The app reminds learners to export a backup after 3 days without one, then every 7 days. Learners can snooze it for 3 days.
- No analytics or tracking are included.

## Things to know

- **Progress is stored in each browser** (localStorage), per device and per web address. It does not sync between devices. Learners should use Backup and Restore in the app to move progress.
- Moving the site to a new address (a new repo name or a custom domain) starts learners with empty progress. Have them back up first.
- Clearing browser data erases progress.
- The service worker only runs on https, so offline use works on the Pages address, not when opening the file directly.
- The site is public. The deck contains no learner data, and the deck text is written for this course.
- Install: on Chrome or Edge use the install icon in the address bar. On iPhone use Share, then Add to Home Screen.
