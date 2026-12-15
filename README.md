# use-pwa

React hook for detecting and handling PWA (Progressive Web App) installation.

[Demo](https://use-pwa.kkweb.io/)

## Why use-pwa

Other PWA install hooks miss the `beforeinstallprompt` event when it fires before React hydration. `use-pwa` captures the event at module load time, so the install button shows up reliably even on the first paint.

Where the browser has the Web Install API (`navigator.install()`, Chrome and Edge 158+ on desktop), `install()` uses it and falls back to the captured event everywhere else. Give your web app manifest an explicit `id`: without one, the browser rejects `navigator.install()` and `install()` falls back to the event — and because that rejection can arrive after the click's user activation has expired, the first click may do nothing until the second.

> Note on iOS: `isSupported` is `false` because iOS does not expose `BeforeInstallPromptEvent`. "Add to Home Screen" there is a manual user gesture, not programmatic. Use `needsManualInstall` to show your own instructions instead of an install button. Since iOS 16.4 this covers Chrome, Edge, Firefox and DuckDuckGo too, not just Safari — but not in-app browsers such as Instagram or LINE, which report the same platform yet cannot add to the home screen.

## Importing has a side effect

Importing `use-pwa` — not calling the hook, just importing it — adds a `beforeinstallprompt` listener to `window` that stays for the life of the page. That is what lets it catch an event fired before React hydrates.

The listener calls `event.preventDefault()`, which stops the browser from showing its own install mini-infobar (Chrome on Android). From then on the install prompt appears only when your code calls `install()`. If you want the browser's default UI, do not import this package on that page.

The package declares `"sideEffects": true` so bundlers keep the listener even when the module is imported only for this effect.

## Installation

```bash
npm install use-pwa
```

## Usage

```tsx
import usePwa from "use-pwa";

function App() {
  const { canInstall, install, isInstalled, needsManualInstall } = usePwa();

  if (isInstalled) {
    return null;
  }

  if (needsManualInstall) {
    return <p>Tap the share button, then Add to Home Screen.</p>;
  }

  return (
    <button disabled={!canInstall} onClick={install}>
      Install PWA
    </button>
  );
}
```

## API

### `usePwa(): PwaData`

| Property             | Type                                     | Description                                                                                                                                      |
| -------------------- | ---------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| `canInstall`         | `boolean`                                | `true` when install prompt is available                                                                                                          |
| `install`            | `() => Promise<UserChoice \| undefined>` | Triggers the install prompt, through `navigator.install()` where available. Never rejects; resolves with `undefined` when no prompt is available |
| `isInstalled`        | `boolean`                                | `true` when running as installed PWA. Updates live, without a reload                                                                             |
| `isSupported`        | `boolean`                                | `true` when the browser has `navigator.install()` or `BeforeInstallPromptEvent`                                                                  |
| `needsManualInstall` | `boolean`                                | `true` when the platform can only install by hand — iOS and iPadOS. Mutually exclusive with `canInstall`                                         |

### `UserChoice`

Returned by `install()` when the user responds to the prompt:

| Property   | Type                        | Description                                                              |
| ---------- | --------------------------- | ------------------------------------------------------------------------ |
| `outcome`  | `"accepted" \| "dismissed"` | User's choice                                                            |
| `platform` | `string`                    | Platform string. Empty through `navigator.install()`, which reports none |

Through `navigator.install()`, `accepted` means the browser's install dialog completed and `dismissed` means the user cancelled it (`AbortError`). If the app is already installed, the browser may show its own UI instead; the API deliberately does not say which happened.

## Features

- Simple 5-property API
- Detects PWA install prompts
- Browser support detection, with an iOS manual-install signal
- Standalone mode detection, kept up to date after install
- SSR compatible
- TypeScript support

## License

MIT
