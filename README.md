# To-Do List App

A clean, responsive to-do list built with vanilla HTML, CSS, and JavaScript — no frameworks or build tools.

## Features

- Add, complete, edit (double-click a task), and delete tasks
- Filter by All / Active / Completed
- "Clear completed" and a live "items left" counter
- Tasks persist across reloads using `localStorage`
- Dark mode toggle (also persisted, and respects system preference on first visit)
- Fully responsive layout

## Run it

Just open `index.html` in a browser — no build step, no dependencies.

Or serve it locally:
```bash
python -m http.server 8000
```
then visit `http://localhost:8000`.

## What I practiced

- DOM manipulation without a framework (`createElement`, event delegation per item)
- `localStorage` for persistence
- CSS custom properties (`:root` variables) to drive light/dark theming
- Structuring vanilla JS with clear state (`tasks` array) and a single `render()` function that redraws the list from that state
