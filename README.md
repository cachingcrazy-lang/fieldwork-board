[README.md](https://github.com/user-attachments/files/31601151/README.md)
# Fieldwork Board

A single-file kanban task board styled like a waterproof field notebook — built for tracking work as it moves from "not started" to "logged."

![status](https://img.shields.io/badge/state-in--memory-lightgrey) ![type](https://img.shields.io/badge/type-single--file%20SPA-6b7353)

## What it is

Three columns — **To Survey → In Progress → Logged** — with drag-and-drop cards, a quick-add input, and a stamped "LOGGED" mark for finished items. No build step, no dependencies beyond a Google Fonts CDN link, no backend.

## Running it

Just open `index.html` in a browser. That's the whole app.

To serve it locally instead of opening the file directly:
```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

Or enable **GitHub Pages** (Settings → Pages → Deploy from branch → `main`) to host it live from this repo.

## Usage

See [`fieldwork-board-cheatsheet.md`](./fieldwork-board-cheatsheet.md) for a beginner walkthrough of adding, moving, and completing tasks.

## Known limitations

- **State is in-memory only.** Refreshing the page resets the board to its sample tasks. This was a deliberate choice to keep the demo simple and avoid browser-storage pitfalls — see [Persistence](#persistence) below if you want to change that.
- Drag-and-drop uses the native HTML5 Drag and Drop API; touch support varies slightly by mobile browser.

## Persistence

If you'd like the board to remember tasks between visits, the two straightforward options are:
- Swap the in-memory `tasks` array for `localStorage`, or
- Add a tiny backend (e.g. a serverless function + database) if you want it shared across devices.

Neither is included here by default — this repo intentionally ships as a zero-dependency single file.

## Project structure

```
.
├── index.html                      # the entire app
└── fieldwork-board-cheatsheet.md   # beginner usage guide
```

## License

Add a license of your choice (MIT is a common default for small demos like this).
