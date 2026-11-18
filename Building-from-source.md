## How it's put together

```
index.html            the whole app, one self-contained file
desktop/              Tauri shell
  build.mjs           copies index.html into dist/, syncs version numbers
  serve.mjs           dev-only static server with correct MIME types
  make-icon.mjs       generates every app icon from raw pixels
  src-tauri/          Rust backend
```

The same `index.html` runs in the browser and inside the desktop shell. It picks its filesystem layer when it loads, either the File System Access API or native calls through Tauri, and the rest of the code doesn't know which. No build step, no bundler, no dependencies.

## Self-hosting the web version

It's one file, so any static server will do. From the folder with `index.html` in it:

```bash
python -m http.server 8000
```

Then open http://localhost:8000/. It has to be served: browsers only hand out folder access on `https` or `localhost`, so a `file://` path won't work. Chromium browsers only, for the reason in [[Troubleshooting]].

## Building the desktop app

You need [Rust](https://rustup.rs/) and Node 20 or newer. On Linux you also need the WebKitGTK development packages:

```bash
sudo apt install libwebkit2gtk-4.1-dev libgtk-3-dev \
  libayatana-appindicator3-dev librsvg2-dev libssl-dev
```

Then:

```bash
cd desktop
npm install
npm run tauri:dev      # with frontend hot reload
npm run tauri:build    # installers land in src-tauri/target/release/bundle/
```

`build.mjs` copies `index.html` into `dist/` and stamps its version into the shell, so the two can't drift. Icons are generated rather than committed, so if `tauri:build` complains about a missing icon, run `node make-icon.mjs` first.

`tauri:dev` serves the app through `serve.mjs` rather than Tauri's own dev server, which hands `index.html` back with the wrong content type and leaves a blank window on Windows.

A build you make yourself won't update itself from my releases unless it's signed with my key, which it won't be. Update it by building again.

## Tests

The archive extraction code has tests, because it's the one place the app writes files that came out of something somebody downloaded:

```bash
cd desktop/src-tauri
cargo test
```

## Sending a change

Open an issue or a discussion first for anything bigger than a fix, so we can agree on the shape of it before you spend the time. Pull requests go against `main`.
