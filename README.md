# Your apps website (privacy + support pages)

Upload everything in this `website` folder to GitHub Pages. Do NOT upload this README if you don't want to – it's harmless either way.

## Put it online (once, about 10 minutes)
1. On github.com click **+** › **New repository**. Name: `apps`. **Public**. Click **Create repository**.
2. Click **uploading an existing file**. Drag in everything inside this `website` folder:
   `index.html`, `support.html`, `style.css`, and the folders `decibel-meter`, `bubble-level`, `compass`, `counter`, `tag-reader` and `word-search`.
   (Dragging folders keeps them as folders.) Click **Commit changes**.
3. Repository **Settings** › **Pages** › Source: **Deploy from a branch** › Branch: **main**, folder **/ (root)** › **Save**.
4. Wait 1–2 minutes. Your site is at `https://YOUR-GITHUB-NAME.github.io/apps/`

## Your links
- Home: `https://YOUR-GITHUB-NAME.github.io/apps/`
- Support URL (App Store Connect, every app): `https://YOUR-GITHUB-NAME.github.io/apps/support.html`
- Decibel Meter privacy: `https://YOUR-GITHUB-NAME.github.io/apps/decibel-meter/privacy.html`
- Bubble Level privacy: `https://YOUR-GITHUB-NAME.github.io/apps/bubble-level/privacy.html`
- Compass GPS privacy: `https://YOUR-GITHUB-NAME.github.io/apps/compass/privacy.html`
- Counter privacy: `https://YOUR-GITHUB-NAME.github.io/apps/counter/privacy.html`
- Word Search Solver privacy: `https://YOUR-GITHUB-NAME.github.io/apps/word-search/privacy.html`
- NFC Reader privacy: `https://YOUR-GITHUB-NAME.github.io/apps/tag-reader/privacy.html`

## Adding another app later
Copy the `bubble-level` folder, rename it (e.g. `stud-finder`), change the app name and what it uses in `privacy.html`,
swap `icon.png`, and add a card for it in `index.html`. Or ask Claude to do it.

## Contact form (no email shown)
The site never shows your email. The "Contact Support" button and the privacy pages link to a contact form.
Form: https://docs.google.com/forms/d/e/1FAIpQLScTP2UkFSoiX69zSM4hJZywPR9zSG1I4XJ1w2napAFvCzrcFA/viewform (used in `support.html` and each `privacy.html`).

## Own domain (optional, later)
Buy e.g. `rihabapps.com`, then in the repository **Settings** › **Pages** › **Custom domain**, type it and follow GitHub's DNS steps. Tick **Enforce HTTPS**.
