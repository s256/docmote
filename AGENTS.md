<!-- bmad:context -->
<!-- Verified 2026-12-04 against 5ab3679. Managed by bmad-project-context; edits inside this block are replaced on refresh. Keep anything you want preserved outside the markers. -->

## docmote

Electron desktop wrapper that loads a self-hosted Docmost instance in a native window with tray support. Electron 35, Vite 6, React 19, npm. Fork of `bandundu/docmote`, maintained for Linux (AppImage). Planning output lives in `_bmad-output/`.

## Policy

- Commit directly to `main`; no feature branches or PRs.
- Linux is the only platform built and tested. Keep the `isMac` branches in `main.js` working as written; never remove or rework the macOS path, since nobody can verify it.

## Where things are

- `main.js`: main process. Window, tray, single-instance lock, external-link handling, and the `save-instance-url` IPC handler.
- `preload.js`: exposes `window.docmoteAPI` and injects CSS into the remote Docmost page (header drag region).
- `src/App.jsx`: the first-launch setup screen only. Once a URL is saved, the app loads the remote instance and this screen is never shown again.

## Running and verifying

- There are no tests or linter, and CI only builds and publishes releases (below). Verify changes by running the app.
- Run `npm run build` before `npm start`. With no saved URL, Electron loads `dist/index.html`, which only exists after a build.
- `npm run dev` serves the setup screen in a plain browser, where `window.docmoteAPI` is undefined. Use it for layout only, and use `npm run build && npm start` to test the Connect flow.
- Run `npm run build` before `npm run dist`. electron-builder packages the existing `dist/` and does not build. Its output (AppImage, `linux-unpacked/`) goes to `release/`, kept separate from Vite's `dist/`.
- `.github/workflows/release.yml` builds the AppImage on every push to `main` and publishes it to the GitHub Release `v<package.json version>`: it creates the release if missing, otherwise replaces the AppImage asset. Bump `version` to get a new release.
- To get the setup screen back, delete `docmote-settings.json` from Electron's userData folder (`~/.config/Docmote/` on Linux; named after `productName`).

## Conventions that differ from defaults

- Closing the window hides it to the tray instead of quitting. Real quits go through `app.isQuitting = true` (tray Quit, `before-quit`). Any new quit path must set it, or `close` will cancel the quit.

<!-- /bmad:context -->
