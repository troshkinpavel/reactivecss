# Plugins

Small CSS libraries built on Reactive CSS. Each is one stylesheet in its own folder, with its tokens and markup
documented at the top of the file. They are not part of the npm package: load them from jsDelivr, or copy the file.

```html
<script src="https://cdn.jsdelivr.net/npm/@reactivecss/core@0.10.0/dist/reactive-css.min.js" defer></script>
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/troshkinpavel/reactivecss@<commit or tag>/plugins/<name>/<name>.css">
```

Pin the link to a commit or a tag, so the file never changes under your page. `@main` always serves the latest
version, and jsDelivr can cache it for up to a day.

| Plugin | What it does | Needs | Features, for a custom build |
|---|---|---|---|
| [shake](shake/shake.css) | A screen shake on the trauma model: hits add trauma, time takes it away, and whatever is marked `.shake` jumps to new random offsets by trauma squared. Hits close together stack. | 0.10 or later | `events,conditions,timers` |

A custom build has only the features a page uses (see [docs/bundle-builder-0.8.md](../docs/bundle-builder-0.8.md)):

```sh
npx reactive-css build --features events,conditions,timers --out reactive-css.custom.min.js
```
