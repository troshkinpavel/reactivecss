# Plugins

Small CSS libraries built on Reactive CSS. Each is one stylesheet in its own folder, with its tokens and markup
documented at the top of the file. They are not part of the npm package.

Serve a plugin from your own site, next to your pages. Reactive CSS ignores `:on()`, `bind:` and the other rules that
act on the page in cross-origin stylesheets (a security rule), so a plugin linked straight from a CDN loads its styles
but never reacts. The runtime itself can come from a CDN. Get a pinned copy of the plugin from jsDelivr:

```sh
curl -o shake.css https://cdn.jsdelivr.net/gh/troshkinpavel/reactivecss@<commit or tag>/plugins/shake/shake.css
```

```html
<script src="https://cdn.jsdelivr.net/npm/@reactivecss/core@0.10.0/dist/reactive-css.min.js" defer></script>
<link rel="stylesheet" href="shake.css">
```

Pin the address to a commit or a tag, so you always get the same file. `@main` gives the latest version, and
jsDelivr can cache it for up to a day.

| Plugin | What it does | Needs | Features, for a custom build |
|---|---|---|---|
| [shake](shake/shake.css) | A screen shake on the trauma model: hits add trauma, time takes it away, and whatever is marked `.shake` jumps to new random offsets by trauma squared. Hits close together stack. | 0.10 or later | `events,conditions,timers` |

A custom build has only the features a page uses (see [docs/bundle-builder-0.8.md](../docs/bundle-builder-0.8.md)):

```sh
npx reactive-css build --features events,conditions,timers --out reactive-css.custom.min.js
```
