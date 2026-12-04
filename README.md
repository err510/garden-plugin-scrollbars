# Theme Scrollbars

A [Digital Garden](https://github.com/oleeskild/digitalgarden) plugin that paints the garden's scrollbars with the active theme's own colours.

Out of the box a garden leaves every scrollbar to the browser: the file tree gets `scrollbar-width: thin` but no colour, and the table of contents, sidebar, backlinks and search panes get the raw system scrollbar. On a dark theme that means a bright grey thumb and a pale track sitting on top of a near-black page — the one element that visibly belongs to another design.

Theme Scrollbars fixes that and nothing else. It is CSS only: no scripts, no build hooks, no network calls.

## Install

In Obsidian: **Settings → Digital Garden → Plugins → Manage plugins → Install from GitHub**, then paste `err510/garden-plugin-theme-scrollbars` and confirm. The site rebuilds and the plugin is live when the build finishes.

By hand, from your garden repository:

```bash
git clone https://github.com/err510/garden-plugin-theme-scrollbars src/plugins/theme-scrollbars
rm -rf src/plugins/theme-scrollbars/.git
git add . && git commit -m "Install theme-scrollbars" && git push
```

## Settings

| Key | Name | Default |
| --- | --- | --- |
| `thickness` | Scrollbar width (px) | `10` |
| `visibility` | When to show scrollbars: `always` / `hover` | `always` |
| `accentOnDrag` | Accent colour while dragging | `true` |
| `stableGutter` | Reserve space for the scrollbar | `false` |

`hover` hides the bar until the pointer enters the scrolling pane, closest to the macOS overlay feel. Touch devices have no hover state and keep the always-visible bar.

`stableGutter` stops content from shifting sideways the moment a scrollbar appears; it costs a permanent blank strip in the scrolling panes.

## Per-note switch

```yaml
---
dg-publish: true
dgNoThemeScrollbars: true
---
```

Turns the plugin off for that note's page.

## What it covers

File tree, sidebar, table of contents, backlinks, search panels, code blocks and wide tables. Colours come from the theme's own variables — `--text-faint`, `--text-muted`, `--text-accent` — so it follows light/dark mode and community themes without extra configuration.

Two implementations ship together:

- `scrollbar-width: thin` + `scrollbar-color`, for Firefox, Chrome 121+ and Safari 18.2+;
- a `::-webkit-scrollbar` block behind `@supports not (scrollbar-color: red red)`, for older engines. That path draws a rounded, inset thumb.

Scroll chaining is contained (`overscroll-behavior: contain`), so reaching the end of the file tree no longer drags the whole page with it.

## Uninstall

Install row → **Uninstall**, or delete `src/plugins/theme-scrollbars/`. The plugin injects a single `<style>` element into `<head>`; nothing else is written.

## License

MIT, see [LICENSE](LICENSE).
