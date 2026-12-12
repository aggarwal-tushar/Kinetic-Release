# Kinetik — Video Speed Controller

**Current Version:** `v1.0.0` · **License:** All Rights Reserved

A clean, lightweight, per-site independent video speed controller (`0.25×` – `4.00×`) for Chrome and Chromium-based browsers (including Comet).

---

## Key Features
- **Independent Per-Site Speeds:** Every domain remembers its own playback speed (`0.25×` to `4.00×` in `0.25×` steps) without affecting other sites.
- **Live Toolbar Speed Badge:** See the active site's playback speed directly on the extension icon.
- **Live Stream Guard:** Automatically keeps live streams at `1.00×`.
- **Smooth HUD Feedback:** Minimal centered toast when adjusting speed or skipping with keyboard shortcuts — no persistent clutter over your video.
- **Built-in Update Checker:** Check for new releases right from the popup footer.
- **100% Local & Private:** All preferences stay in your browser (`chrome.storage.local`). Nothing is tracked or sent externally.

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `S` / `D` | Decrease / increase speed by `0.25×` (`0.25×` – `4.00×`) |
| `J` / `L` | Rewind / advance `10s` (accumulates on repeated taps/holds) |
| `R` | Toggle between `1.00×` and your last non-`1×` speed |
| `B` | Hold for temporary `2.00×` boost |

---

## Download & Installation
1. Go to the [**Latest Release (`v1.0.0`)**](https://github.com/aggarwal-tushar/Kinetik/releases/latest) and download **`Kinetik-v1.0.0.zip`**.
2. Extract the downloaded ZIP file.
3. Open `chrome://extensions` (or `comet://extensions`) in your browser.
4. Enable **Developer mode** (top right).
5. Click **Load unpacked** and select the extracted `Kinetik` folder.

---

## Browser Compatibility
- Google Chrome (Manifest V3)
- Comet Browser
- Microsoft Edge, Brave, Arc, and other Chromium-based desktop browsers

---

## Support & Feedback
Have a question, found a bug, or want to suggest a feature?
[**Submit Support / Feedback Form →**](https://forms.gle/cUnFR2xiqvVtmkDY9)

---

## License
**All Rights Reserved.** See [LICENSE](./LICENSE) for full terms.
