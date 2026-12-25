# Manuscript landing page

The public landing page for Manuscript at manuscript.faith. It is a static site served by GitHub Pages from `main`: `index.html` and `privacy.html`, with styles in `css/` and images in `images/`. There is no build step.

```bash
python3 -m http.server 8000
```

## Contributor rules

- This repository is public. Do not add private links, customer or account details, credentials, internal task identifiers or unreleased product plans to any file or commit message.
- GitHub Pages serves this repository from `main`, including its Markdown files, so a push is a publish. Get Douglas's approval before pushing a visible change.
- Keep the App Store link and the privacy page address working. Store listings and the shipped app link to them.
- The privacy text is a legal statement. Change its meaning only when Douglas asks, and keep it true to what the app does.
- The app itself lives in a separate repository. Nothing here is app code.
- Once a commit is pushed, do not amend, rebase or force-push it; make a corrective commit.
