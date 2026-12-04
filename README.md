# Huddle

Find a date your friends can make. Huddle is a tiny scheduling poll: pick the days you're free over the next 14 days, share a link, and see which days work for the most people.

It is a single static file (`index.html`) with no build step, no dependencies and no backend of your own.

<p align="center">
  <img src="docs/host-light.png" width="260" alt="Host view in light mode: plan form, day picker with best days marked">
  <img src="docs/host-dark.png" width="260" alt="Host view in dark mode">
  <img src="docs/friend-light.png" width="260" alt="Friend view: tap the days you can make">
  <img src="docs/host-qr.png" width="260" alt="Invite link with a QR code friends can scan">
</p>

## How it works

1. **Host** creates a poll (title, their name, start date) and marks the days they can make.
2. The host shares an invite link (`#p=...`) or lets friends scan its QR code. The poll is encoded in the URL hash.
3. **Friends** open the link, enter their name and pick their days. They send back a reply link (`#r=...`) or the reply is delivered automatically.
4. The host sees a ranked list of days, with the best days highlighted, and can add the chosen day to their calendar (`.ics`).

Replies and the host's latest plan are relayed through [ntfy.sh](https://ntfy.sh) (topic prefix `huddle-`) so results update live via server-sent events. If the relay is unreachable, reply links still work by hand.

Features: ranked results with a "Best" marker, live updates, replace-by-name replies, one-tap link copy, a QR code for every invite and reply link, a 📷 Scan shortcut, all-day calendar export, light/dark theme, accessible validation and a confirm dialog, and a mobile-friendly layout.

## Run it

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

Then visit http://localhost:8000. Any static host (GitHub Pages, Netlify, etc.) works.

## QR codes and scanning

Every invite and reply link also shows a QR code, generated in the page by a small built-in encoder (no library, works offline). The 📷 **Scan** button in the header opens the camera and opens the poll when it sees a Huddle code. This uses the browser `BarcodeDetector` API (Chrome and Android). Elsewhere, the dialog points you to the phone's own camera app, which opens the link as usual. Camera access needs HTTPS or `localhost`.

## Data and privacy

- The poll lives in your browser's `localStorage` (`huddle.poll`, `huddle.onboarded`, `huddle.theme`). Open the host link in the same browser you created the poll in.
- Names, dates and titles are sent to the ntfy.sh relay for syncing; don't put anything sensitive in a poll.
- All links are validated against a strict shape before use, and all user text is HTML-escaped.

## Tests

`selfTest()` runs on every page load and throws if a core function (tally, merge, link validation, escaping, ranges, `.ics`) regresses. Check the browser console.

## Credits

Built with Claude Code at the Claude Code event in Berlin.

UI cleaned up following [unslop](https://heydamir.design/unslop) by Damir Sokolovsky (CC BY 4.0). Theme tokens follow shadcn/ui (neutral).
