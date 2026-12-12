# ShellCat suite site

A single static page for GitHub Pages: `index.html`, `assets/` (stylesheet and app icons) and
`screenshots/` (WebP, captured from the apps with demo data only). No build step, no external
fonts or scripts. `.nojekyll` makes Pages serve the files as they are.

## Download links

All download buttons come from one block near the end of `index.html`:

```js
const SUITE_REPO = 'Rudro085/suite-site';
const APPS = { shellcat: { …, repo: 'Rudro085/shellcat-site', windows: '…', linux: '…' }, kite: { … }, … };
```

Each button links to `https://github.com/<repo>/releases/latest/download/<file>`, so:

1. Create a release in `SUITE_REPO`, mark it **latest**, and upload the four installers from
   `release/` with exactly these names: `Kite-amd64-installer.exe`, `NoteCat-amd64-installer.exe`,
   `GoldenApi-amd64-installer.exe`, `GroundHog-amd64-installer.exe` (plus `SHA256SUMS`).
2. ShellCat keeps its own release in `Rudro085/shellcat-site` (the in-app updater reads it):
   `release/shellcat2/` holds the 2.0.0 installer, .deb and SHA256SUMS.
3. Only ShellCat has a Linux package so far; the other apps have `linux: null`, which shows "Linux package
   coming". When you build the .deb packages, put their exact file names there (and update the
   Linux text in the hero note and the Install section). Update `version:` with each release.

`release/` is git-ignored: the installers belong in GitHub Releases, not in the Pages repo.

## Publish

Push `index.html`, `assets/`, `screenshots/`, `.nojekyll` and `.gitignore` to the repository,
then Settings → Pages → Deploy from branch → `main` / root.
