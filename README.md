# Brain Feed

A private place to dump thoughts. Type like you're texting, and it files things for you:

| You type | It becomes |
|---|---|
| `remind me to call the pharmacy tomorrow at 3` | reminder, Tue 3:00 PM |
| `don't forget to email Mozhgon friday morning` | reminder, Fri 9:00 AM |
| `remind me to stretch in 20 minutes` | reminder, 20 min from now |
| `add milk, eggs and bread to groceries` | 3 items on the Groceries list |
| `packing list: socks, charger` | new Packing list |
| anything else (add `#tags` anywhere) | a note card |

The line above the text box shows how it'll be saved before you hit Enter.

It's one HTML file with no server and no account. Everything is stored on the device you use it on.

## Put it on GitHub Pages

1. Create a new repo (e.g. `brain-feed`). It can be private if your plan allows Pages on private repos; otherwise make it public. Your *data* is never in the repo either way.
2. Upload all the files in this folder to the repo root: `index.html`, `sw.js`, `manifest.json`, `icon-192.png`, `icon-512.png`, `apple-touch-icon.png`, `README.md`.
3. **Settings → Pages → Build and deployment → Deploy from a branch → `main` / `(root)` → Save.**
4. After a minute it's live at `https://<your-username>.github.io/brain-feed/`.

## Install it on your phone

- **iPhone (Safari):** open the link → Share → **Add to Home Screen**. Open it from the home-screen icon from then on. Notifications only work from the installed icon, not from a Safari tab (iOS 16.4+).
- **Android (Chrome):** open the link → ⋮ menu → **Install app** (or use ⋯ → Add to home screen inside Brain Feed).

## Reminders and notifications

- A reminder stays until you tap **Done**. **+1 hr** and **Tomorrow** snooze it.
- When you open the app, anything due shows in a red banner at the top, and the Reminders chip shows a count.
- Turn on pings in **⋯ → Turn on notifications**. You'll get one notification when a reminder comes due **while the app is open or was used recently**. Phones pause web apps in the background, so this can't guarantee a ping while the app is fully closed. That would need a push server.

## Backups (important)

Data lives in that one browser on that one device. Clearing site data or uninstalling the app erases it.
- **⋯ → Export backup** downloads a `.json` file. Do this now and then.
- **⋯ → Import backup** merges a backup in. You can also use this to move data between your phone and laptop.

## Updating

If you change `index.html`, also change `VERSION` in `sw.js` (e.g. `brainfeed-v2`) so installed copies pick up the new version. It may take one extra open of the app before the update shows.
