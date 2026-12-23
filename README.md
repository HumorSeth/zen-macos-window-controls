# macOS Window Controls

A titlebar mod for **Zen Browser on Windows**: it turns the Close / Minimize / Maximize buttons into macOS-style red, yellow and green traffic-light dots and moves them to the far left of the titlebar. The menu button is also replaced with the Zen ring logo.

The button styling is inspired by [Nebula](https://github.com/JustADumbPrsn/Zen-Nebula): at rest the buttons are translucent frosted-glass gray dots; on hover they fill red / yellow / green and reveal the × / − / ＋ glyphs; when the window loses focus the whole row fades.

Pure CSS, no scripts. Tested on Zen Browser **1.27.1b** (Windows 10/11).

![preview](assets/preview.png)

## Sine Install Source

In Sine's Mods page, type this into the custom install box:

```
HumorSeth/zen-macos-window-controls
```

Full URL: <https://github.com/HumorSeth/zen-macos-window-controls>

## Features

- Moves the three buttons to the far left of the titlebar, left to right: red (Close), yellow (Minimize), green (Maximize)
- 13 px dots with a 7 px gap; colored with glyphs on hover, slight press scale, and the whole row dims to 50% when the window is unfocused
- Replaces the ⋯ menu button with the Zen ring logo (Nebula-style: `about-logo.svg`, grayscale, scaled 1.7×; automatically darkened on light themes)
- Works on both dark and light themes
- Five toggles in the mods settings panel
- Pure CSS, no scripts; its selector priority beats the window-button rules in Nebula and Zia, so they can coexist
- Supports expanded / collapsed sidebar and the single-toolbar layout
- Compact mode compatible: when the sidebar pops out, the three dots appear at the top of the sidebar (and stay visible even with Zia enabled)
- Restores Zen's original page frame when Zia is installed: real gap from `zen.theme.content-element-separation`, `--zen-big-shadow` and native radius instead of Zia's 6px rounded card with its 0.5px outline. On by default; check `Keep Zia's rounded page card` to get Zia's card back
- Nebula-style workspace dock: a flat translucent pill with the active space's icon, a soft dot for every other space, and Nebula's hover magnification. On by default; check `Keep the theme's own space switcher` to opt out
- No white page-loading placeholder: Zia's pure-white `--zia-page-loading-bg` is replaced with Zen's transparent browser, so loading a page never flashes a white card

## Installation

### 1. Prerequisite (one-time)

1. Type `about:config` in the address bar and press Enter, then click "Accept the Risk and Continue".
2. Search for `zen.view.experimental-force-window-controls-left` and set it to `true`.
3. Fully quit Zen and reopen it so the preference takes effect.

> Why this preference is still needed: Zen's "force left" only moves the buttons earlier in the DOM, but Firefox natively sets `order: 1000` on `.titlebar-buttonbox-container` (only macOS gets `-2`), so the buttons still visually sit at the right end of the row. This mod adds `order: -2 !important` so the buttons actually snap to the far left.

### 2. Install with Sine (recommended)

1. Open Sine's Mods page.
2. Scroll to the bottom and find the custom install box (placeholder `username/repo (folder if needed)`, described above as "or, add your own locally from a GitHub repo.").
3. Enter `HumorSeth/zen-macos-window-controls`, or paste `https://github.com/HumorSeth/zen-macos-window-controls`.
4. Click Install; Sine reads `theme.json` and `chrome.css` from the repo and loads the mod.
5. Restart Zen and confirm **macOS Window Controls** is enabled in the Mods list.

### 3. Verify it works

- Three frosted-gray dots appear at the far left of the titlebar; hovering fills them red / yellow / green and shows × / − / ＋.
- The **macOS Window Controls** entry and its five toggles appear in the Mods panel.
- If the buttons are still on the right: make sure the preference in step 1 is `true`, Zen has been restarted, and the sidebar is not set to expand on the right.

### Manual install (without the Sine page)

Copy `chrome.css` to `%APPDATA%\zen\Profiles\<profile>\chrome\sine-mods\<any-mod-name>\chrome.css` and register it as enabled in the `mods.json` in the same directory (Sine rebuilds the import sheet on startup).

## Preferences

| Preference | Default | Description |
|---|---|---|
| `macos-window-controls.always-color` | `false` | Show red/yellow/green even at rest (default: frosted gray, colored on hover) |
| `macos-window-controls.hide-glyphs` | `false` | Hide the × / − / ＋ glyphs on hover |
| `macos-window-controls.default-menu-icon` | `false` | Keep the default ⋯ menu icon (default: show the Zen ring logo) |
| `macos-window-controls.keep-zia-page-card` | `false` | Off by default: the mod restores Zen's original page frame (big shadow, native radius, `zen.theme.content-element-separation` gap). Turn on to keep Zia's rounded 6px card with its thin outline |

## Known Limitations

- `zen.view.experimental-force-window-controls-left` is an official experimental Zen preference and may change in future versions.
- Windows only (`@media (-moz-platform: windows)`); macOS already has native traffic lights.
- If the sidebar is set to expand on the right, button placement is controlled by Zen; this mod only handles the appearance.
- In compact mode with the sidebar fully collapsed, the buttons hide together with the sidebar; they appear when you hover the left edge of the window or expand the sidebar (same as Zen's native compact-mode behavior on macOS).
- Coexists with Nebula's `nebula-macos-style-buttons`, but running both styles is redundant, so pick only one.
- Only tested on Zen 1.27.1b; newer versions have not been verified individually.

## File Structure

```
theme.json          Mod manifest (read by Sine)
chrome.css          All styles
preferences.json    Settings panel entries (4 toggles)
assets/preview.png  Preview image
LICENSE             MIT
```

## License

Code is released under MIT. If submitted to the official Zen mods store, the entry must be licensed under CC BY-NC-SA 4.0.
