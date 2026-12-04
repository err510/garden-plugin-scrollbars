# Theme Scrollbars

A [Digital Garden](https://github.com/oleeskild/digitalgarden) plugin that gets the browser's scrollbars out of the way — hidden by default, drawn in the theme's own colours when you want them.

<img width="295" height="800" alt="CleanShot 2026-12-04 at 18 06 02" src="https://github.com/user-attachments/assets/78749c8c-b9fe-46ee-91af-75005b324947" />

Out of the box a garden leaves every scrollbar to the browser: the file tree gets `scrollbar-width: thin` but no colour, and the table of contents, sidebar, backlinks and search panes get the raw system scrollbar. On a dark theme that means a bright grey thumb and a pale track sitting on top of a near-black page — the one element that visibly belongs to another design.

**Default behaviour: no scrollbar is drawn and no gutter is reserved.** Wheel, trackpad, touch and keyboard scrolling are untouched; the panes still scroll exactly as far as they did. If you would rather keep something on screen, switch `visibility` to `hover` or `always`.

CSS only: no scripts, no build hooks, no network calls.

## Install

In Obsidian: **Settings → Digital Garden → Plugins → Manage plugins → Install from GitHub**, then paste `err510/garden-plugin-theme-scrollbars` and confirm. The site rebuilds and the plugin is live when the build finishes.

By hand, from your garden repository:

```bash
git clone https://github.com/err510/garden-plugin-theme-scrollbars src/plugins/theme-scrollbars
rm -rf src/plugins/theme-scrollbars/.git
git add . && git commit -m "Install theme-scrollbars" && git push
```

## Settings

One setting.

| Key | Name | Default |
| --- | --- | --- |
| `visibility` | When to show scrollbars: `hidden` / `hover` / `always` | `hidden` |

- **`hidden`** — nothing is drawn and no space is reserved. Scrollbars are gone, scrolling is not.
- **`hover`** — invisible at rest, themed bar appears while the pointer is inside the pane. Closest to the macOS overlay feel, but on platforms with classic scrollbars a thin strip stays reserved.
- **`always`** — a themed bar is visible all the time.

Width is fixed at 10px and there is no `scrollbar-gutter` option: this plugin never reserves space. If you want a different thickness, override the variable in your own CSS (`--dg-scroll-size`), no setting needed.

## Per-note switch

```yaml
---
dg-publish: true
dgNoThemeScrollbars: true
---
```

Turns the plugin off for that note's page.

## What it covers

File tree, sidebar, table of contents, backlinks, search panels, code blocks and wide tables.

The right column is a single pane on desktop: the local graph, table of contents and backlinks sit one after another and scroll together on the sidebar's own bar. The nested scrollers are flattened — `.sidebar-container`, `.sidebar .toc`, `.toc-container`, `.backlinks` and `.backlink-list` all lose their `max-height` and `overflow`, so nothing inside can grow a second bar. Below 1401px the sidebar becomes a bottom sheet that already scrolls as one, so it is left alone.

The file tree is targeted through `.filetree-wrapper` and every descendant (plus the older `.filetree` container), with `!important` on the hide rules — the template itself styles `.filetree-sidebar > .folder` at the same specificity, and an inner scroller was slipping through. If you need to bring a scrollbar back on some pane, your own rule in `src/site/styles/user/` needs `!important` to win.

- `hidden`: `scrollbar-width: none` plus `::-webkit-scrollbar { display: none }`, scoped to those panes — the page's own scrollbar is left alone.
- `hover` / `always`: `scrollbar-width: thin` + `scrollbar-color`, for Firefox, Chrome 121+ and Safari 18.2+, with a `::-webkit-scrollbar` block behind `@supports not (scrollbar-color: red red)` for older engines. That path draws a rounded, inset thumb.

Colour comes from the theme's own variables, so it follows light/dark mode and community themes without extra configuration. The thumb sits at the theme's border colour, softened: barely a shade off the pane behind it rather than a grey bar laid over the page. Hover steps one notch further.

Scroll chaining is contained on the two real scrollers — the right column and the file tree — so neither drags the whole page with it when you hit its end. It is deliberately *not* set on the panes inside them: a pane that cannot scroll but still counts as a scroll container swallows the wheel at its own edge, which is what makes a TOC feel dead under the pointer.

## Worth knowing

With `hidden`, a mouse user has no rail to drag — they scroll the pane with the wheel. If that matters for your readers, use `hover`: the bar appears as soon as the pointer enters the pane, so dragging is still available.

## Uninstall

Install row → **Uninstall**, or delete `src/plugins/theme-scrollbars/`. The plugin injects a single `<style>` element into `<head>`; nothing else is written.

## Changelog

- **2.0.0** — settings cut back to one. The width and accent-while-dragging options are gone; width is fixed at 10px and the bar no longer changes colour while dragged.
- **1.4.0** — the wheel works everywhere over the right column. `overscroll-behavior: contain` is now only on the column and the file tree; the panes inside never scroll, so none of them can trap the wheel. The TOC and backlinks are flattened at every width, not just on desktop, which also fixes the 1001–1400px case where the template's own sidebar nesting differs.
- **1.3.0** — the right column scrolls as one list. `.sidebar` becomes the scroller and every nested pane (`sidebar-container`, `toc`, `toc-container`, `backlinks`, `backlink-list`) is flattened, so the table of contents no longer keeps a bar of its own. Desktop only; the mobile bottom sheet is untouched.
- **1.2.0** — first attempt at a shared right-column bar (insufficient: a nested pane could still scroll), plus a reliable file-tree hide.
- **1.1.1** — the thumb is now a shade off the pane behind it (the theme's border colour, softened) instead of a mid-grey bar. Hover deepens it one notch.
- **1.1.0** — scrollbars hidden by default, no reserved gutter. `visibility` gains a `hidden` mode and becomes the default; the `stableGutter` setting is gone.
- **1.0.0** — first release.

## License

MIT, see [LICENSE](LICENSE).
