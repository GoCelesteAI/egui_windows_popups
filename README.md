# egui Windows & Popups — Post Manager

**Learn egui in Neovim — Episode 22**

Build a Post Manager with floating windows and confirmation dialogs. Open posts in resizable windows, create new posts via a form window, and delete with a centered confirmation popup.

## Prerequisites
- Rust installed ([rustup.rs](https://rustup.rs))

## Run
```bash
cargo run
```

## Key Concepts
- `egui::Window::new()` — create floating windows
- `.open(&mut bool)` — toggle window visibility
- `.resizable()` / `.collapsible()` — window behavior
- `.anchor(Align2::CENTER_CENTER, [0.0, 0.0])` — centered dialogs
- `.default_size()` — initial window dimensions
- `TopBottomPanel` toolbar with buttons

## Series
Part of the [Learn egui in Neovim](https://www.youtube.com/@GoCelesteAI) series.
