# Theme Scrollbars

Sets what the garden's scrollbars do — hidden by default, shown on hover, or always visible.

A plugin for [Digital Garden](https://github.com/oleeskild/digitalgarden) sites.

![screenshot](screenshot.gif)

## Install

Paste this repo's URL into **Settings → Digital Garden → Plugins → Install from GitHub** in Obsidian, or copy this folder into `src/plugins/theme-scrollbars/` in your garden repo.

## Settings

| Key | Setting | Default |
| --- | --- | --- |
| `visibility` | When to show scrollbars: `hidden`, `hover`, `always` | `hidden` |

`hidden` draws no scrollbar. `hover` shows it while the pointer is inside the pane. `always` keeps it visible. Scrolling is unaffected in all three.

## Per-note opt-out

```yaml
---
dgNoThemeScrollbars: true
---
```

## License

MIT, see [LICENSE](LICENSE).
