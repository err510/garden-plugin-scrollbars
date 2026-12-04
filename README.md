# Theme Scrollbars

Scrollbars that belong to the page: hidden by default, drawn in the theme's own colours when you want them, never reserving a gutter.

A plugin for [Digital Garden](https://github.com/oleeskild/digitalgarden) sites.

![screenshot](screenshot.gif)

A garden hands every scrollbar to the browser. The file tree gets `scrollbar-width: thin` but no colour, and the table of contents, sidebar, backlinks and search panes get the raw system scrollbar — on a dark theme, a bright grey thumb and a pale track sitting on a near-black page, the one element that visibly belongs to another design.

This plugin takes those scrollbars back. It is CSS only: no scripts, no build hooks, no network calls.

## What it does

- **Hidden by default.** No bar is drawn and no space is reserved. Wheel, trackpad, touch and keyboard scrolling are untouched.
- **One bar for the right column.** Local graph, table of contents and backlinks flow as one list and scroll on the column's single bar, top to bottom.
- **No wheel traps.** The panes inside the column never scroll on their own, so nothing between the pointer and the real scroller can swallow the wheel.
- **A shade off the surface.** The thumb is the theme's border colour, softened — barely different from the pane behind it, not a grey bar laid over the page. Hover deepens it one notch.
- **Nothing reserved.** No `scrollbar-gutter` anywhere; content never shifts sideways when a bar would have appeared.
- **Covers old and new markup.** Both the current `.filetree-wrapper` structure and older gardens that still ship a `.filetree` container.

## Install

Paste this repo's URL into **Settings → Digital Garden → Plugins → Install from GitHub** in Obsidian, or copy this folder into `src/plugins/theme-scrollbars/` in your garden repo.

## Settings

| Key | Setting | Default |
| --- | --- | --- |
| `visibility` | When to show scrollbars: `hidden`, `hover`, `always` | `hidden` |

`hidden` draws no scrollbar and reserves no space. `hover` shows the themed bar only while the pointer is inside the pane — closest to the macOS overlay feel, though on platforms with classic scrollbars a thin strip stays reserved. `always` keeps the bar visible.

## Per-note opt-out

```yaml
---
dgNoThemeScrollbars: true
---
```

## Customizing

Width and colours are CSS variables, so a rule in `src/site/styles/user/` is enough:

```css
:root {
  --dg-scroll-size: 10px;
  --dg-scroll-thumb: color-mix(in srgb, var(--background-modifier-border) 55%, transparent);
  --dg-scroll-thumb-hover: color-mix(in srgb, var(--text-faint) 55%, transparent);
}
```

A lower percentage means a fainter thumb. In `hidden` mode the rules carry `!important`, so overrides that need to win there need it too.

## Worth knowing

With `hidden`, a mouse user has no rail to drag and scrolls the pane with the wheel. Set `visibility` to `hover` if that matters for your readers: the bar appears as soon as the pointer enters the pane.

## Uninstall

Remove the plugin from the install row in Obsidian, or delete `src/plugins/theme-scrollbars/`. It injects a single `<style>` element into `<head>`; nothing else is written.

## License

MIT, see [LICENSE](LICENSE).
