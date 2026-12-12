# Kinetik — Video Speed Controller

A lightweight, per-site independent video speed controller (`0.25×` – `4.00×`) for Chrome and Chromium-based browsers (including Comet), built with a clean, adaptive light/dark UI.

## Features
- **Independent Per-Site Speeds:** Each website remembers its own playback speed (`0.25×` to `4.00×` in `0.25×` steps) without leaking across tabs.
- **Toolbar Speed Badge:** Live per-tab speed readout right on the extension icon.
- **Live Stream Guard:** Automatically keeps live streams at `1.00×`.
- **Keyboard Shortcuts:**
  - `S` / `D` — Decrease / increase speed by `0.25×`
  - `J` / `L` — Rewind / advance `10s` (accumulates on repeated presses)
  - `R` — Toggle between `1.00×` and your last non-`1×` speed
  - `B` — Hold for temporary `2.00×` boost
- **Zero Tracking:** All preferences are stored locally in your browser.

## Download & Install
1. Go to the [**Releases**](https://github.com/aggarwal-tushar/Kinetik/releases/latest) page and download `Kinetik-v1.0.0.zip`.
2. Extract the downloaded ZIP folder.
3. Open `chrome://extensions` (or `comet://extensions`) in your browser.
4. Enable **Developer mode** (top right).
5. Click **Load unpacked** and select the extracted `Kinetik` folder.

## Support & Feedback
Have a question, bug report, or suggestion? [Submit feedback here](https://forms.gle/cUnFR2xiqvVtmkDY9).

## License
**All Rights Reserved.** See [LICENSE](./LICENSE) for terms.
