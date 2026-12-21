<p align="center">
  <img src="icons/icon128.png" width="88" height="88" alt="Lazarus red ankh logo">
</p>

<h1 align="center">Lazarus: Form Recovery</h1>

<p align="center">Saves what you type into forms and brings it back after a crash, a closed tab, or a stray navigation.</p>

<p align="center">
  <a href="LICENSE.txt"><img src="https://img.shields.io/badge/license-GPL--3.0-c8102e" alt="License: GPL-3.0"></a>
  <img src="https://img.shields.io/badge/manifest-v3-c8102e" alt="Manifest V3">
  <a href="https://addons.mozilla.org/en-US/firefox/addon/lazarus-form-recovery/"><img src="https://img.shields.io/badge/Firefox-add--on-c8102e" alt="Firefox add-on"></a>
</p>

<p align="center">
  <a href="https://addons.mozilla.org/en-US/firefox/addon/lazarus-form-recovery/"><strong>Install for Firefox</strong></a>
</p>

## Screenshots

| Popup: saved drafts | Settings: security |
| --- | --- |
| <img src="assets/screenshots/popup.png" width="320" alt="Saved form drafts with restore, history, pin and delete actions"> | <img src="assets/screenshots/security.png" width="320" alt="Lazarus settings Security tab with change PIN, remove PIN and erase all drafts"> |

## What it does

Lazarus records the text you type into form fields and keeps a local history of every draft, so a crash, a lost tab, or an accidental navigation does not cost you your words. It is an independent Manifest V3 revival of the classic Lazarus Form Recovery extension, not the original add-on.

Everything stays in your browser profile. There is no account, cloud sync, analytics, or network requests, as currently implemented.

## Installation

**Firefox** — install from [addons.mozilla.org](https://addons.mozilla.org/en-US/firefox/addon/lazarus-form-recovery/). Requires Firefox 140 or later, or Firefox for Android 142 or later.

**Source code** — [github.com/swiss9/lazarus-revived](https://github.com/swiss9/lazarus-revived). To run it from source, see [Development](#development).

### Install on Android browsers

Tested on **Quetta Browser** and **Titanium Browser**. Both install the Chromium build from a ZIP of `dist/chromium`. Other Android browsers may work if they support Chromium extensions; browsers without extension support cannot load it.

1. On a computer, run `npm run build:chromium` and ZIP the `dist/chromium` folder. The script does not create a ZIP itself.
2. Copy the ZIP to the Android device.
3. Open the browser's extensions page and enable **Developer mode**.
4. Import or unpack the ZIP there.
5. Enable Lazarus, then open it from the browser's extensions menu or toolbar.

Not every Android browser supports extensions, and some extension APIs may be missing. Lazarus guards `contextMenus` and `commands`, and the **Palette** button in the popup footer replaces the keyboard shortcut on Android.

## Features

- **Automatic capture** — text, search, email, URL, tel, number and textarea fields are saved as you type.
- **Sensitive fields skipped** — password, card, one-time-code and recovery-phrase fields are ignored unless you enable password saving.
- **Per-field history** — the last 10 versions of each field are kept, so you can go back further than the newest draft.
- **Resurrect a page** — restore every saved field at once from the popup or the right-click menu.
- **In-field ankh** — click the small ankh beside a field to see and restore its saved versions.
- **Command palette** — `Ctrl+Shift+L` (`⌃⇧L` on macOS) opens a searchable list of drafts for the current page. On Android, use **Palette** in the popup footer.
- **Filter and browse** — search the vault from the popup, with page/all scopes.
- **Pin, set current, forget** — keep a draft at the top, promote an older version, or remove one.
- **Silenced sites** — stop recording a site from its popup or right-click menu.
- **Optional PIN vault** — encrypt the vault with AES-256-GCM and a PBKDF2-SHA-256 key, with inactivity auto-lock.
- **Import and export** — plain JSON backup of every draft.
- **Retention controls** — drafts expire after 30 days by default; the period is configurable. Pinned drafts are kept.

## Browser compatibility

| Browser | Availability |
| --- | --- |
| Firefox 140+ (desktop) | Published on [addons.mozilla.org](https://addons.mozilla.org/en-US/firefox/addon/lazarus-form-recovery/). |
| Firefox for Android 142+ | Published on addons.mozilla.org. The popup is a bottom sheet and the in-field ankh uses finger-sized targets. Context menus are desktop-only because Firefox for Android does not expose the `contextMenus` API. |
| Chromium desktop browsers | A Chromium build is available for desktop browsers that support extensions. Its manifest sets `minimum_chrome_version` 121. There is currently no Chrome Web Store or Edge Add-ons listing. |
| Android browsers | The Chromium build also works on compatible Android browsers with extension support. See [Android installation](#install-on-android-browsers). |

## Privacy and security

- All data lives in `browser.storage.local`. There is no account, cloud sync, analytics, or network requests, as currently implemented.
- The vault is **unencrypted by default**. Set a PIN in **Settings → Security** to encrypt drafts with AES-256-GCM; the key is derived with PBKDF2-SHA-256 (600,000 iterations) and kept for the session only.
- The PIN cannot be recovered. Removing the PIN stores the vault as plain text again.
- Export files are unencrypted JSON. Store them somewhere safe.
- Drafts are capped at 500 entries, 10 versions per field and 10,000 characters per version.
- If the browser clears extension storage (for example, “Clear browsing data” with site data selected), drafts are deleted with it.

See [PRIVACY.md](PRIVACY.md) for the full policy.

## Development

```sh
npm install
npm start                 # run in Firefox with a temporary add-on
npm run start:android     # run on Firefox for Android over USB
npm run lint              # web-ext lint
npm run build             # AMO-ready ZIP in web-ext-artifacts/
npm run build:chromium    # unpacked Chromium build in dist/chromium/
npm run clean             # remove dist/ and web-ext-artifacts/
```

### Load the Firefox add-on manually

Open `about:debugging#/runtime/this-firefox`, choose **Load Temporary Add-on…** and select `manifest.json`. The temporary add-on is removed when Firefox closes; signed AMO builds persist normally.

### Load the Chromium desktop build

Run `npm run build:chromium`, open `edge://extensions` or `chrome://extensions`, enable **Developer mode**, choose **Load unpacked** and select `dist/chromium`. The script rewrites the manifest for Chromium (`background.service_worker`, `minimum_chrome_version` 121, no `browser_specific_settings`). It does not create a ZIP; archive the folder yourself if you need one.

For Android browsers, see [Install on Android browsers](#install-on-android-browsers).

### Release

Update the version in `manifest.json` and `package.json`, then run `npm run build:all`. Upload the Firefox ZIP from `web-ext-artifacts/` to AMO, and the Chromium folder to your own distribution channel.

`npm run lint` checks the Firefox package only.

## Credits

Thanks to the original **Lazarus Form Recovery** add-on and its authors. It rescued a lot of lost text before it was abandoned, and this project exists because of it. This is an independent revival, not the original add-on.

## License

GNU General Public License v3.0. See [LICENSE.txt](LICENSE.txt).
