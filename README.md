# Docmote

Minimal Linux desktop client for [Docmost](https://docmost.com), the open-source collaborative wiki and documentation platform.

Docmote opens your self-hosted or team-hosted **Docmost instance** in a native window with a system tray icon. It ships as a Linux AppImage.

This is a fork of [bandundu/docmote](https://github.com/bandundu/docmote), which targets macOS. This fork is maintained for Linux; only the AppImage is built and tested.

<img width="1245" alt="Docmote window showing a Docmost instance" src="https://github.com/user-attachments/assets/0c08a259-43ff-4cac-8e40-db59cf42c0f0" />

---

### Features

- Enter your Docmost instance URL once on first launch; it is saved for later launches.
- Tray icon: closing the window hides it to the tray. Click the tray icon or choose **Show Docmote** to bring it back, and **Quit** to exit.
- Single instance: launching Docmote again focuses the running window.
- Links to other sites open in your default browser.

---

### Download

Download the latest `Docmote-<version>.AppImage` from the [Releases page](https://github.com/s256/docmote/releases).

Make it executable and run it:

```sh
chmod +x Docmote-<version>.AppImage
./Docmote-<version>.AppImage
```

Some distributions need FUSE 2 (`libfuse2` / `fuse-libs`) to run AppImages.

A new release is published for every version, and the AppImage is rebuilt on each push to `main`.

---

### Build from source

Requires Node.js 22 and npm.

```sh
npm ci
npm run build   # build the setup screen into dist/
npm start       # run the app from source
npm run dist    # package the AppImage into release/
```

Run `npm run build` before `npm start` or `npm run dist`; neither builds the setup screen on its own.

---

### Reset the saved instance URL

Delete the settings file and restart Docmote to see the setup screen again:

```sh
rm ~/.config/Docmote/docmote-settings.json
```

---

### License

This project is MIT licensed.

It wraps the [Docmost](https://github.com/docmost/docmost) web platform, which is licensed under AGPL 3.0.
