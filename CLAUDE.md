# CLAUDE.md

Guidance for working on Huddle, a single-file scheduling poll app. See `README.md` for what it does.

## Layout

- `index.html` is the entire app: inline `<style>`, a tiny head script (theme, runs before paint) and one main `<script>`.
- No build, package manager, framework or tests directory. Keep it that way unless asked.

## Run and verify

- Serve with `python3 -m http.server 8000` and open `http://localhost:8000`.
- `selfTest()` runs on load and throws on failure. After changing pure logic (`tally`, `merge`, `runs`, `ics`, validators), extend `selfTest()` and confirm the console has no errors (e.g. with Playwright).
- Check both light and dark themes and a narrow mobile viewport for UI changes.

## Code map (main script)

- Constants/helpers: `N` (14 days), `KEY`/`SEEN` storage keys, `esc`, `store`, date helpers (`iso`, `date`, `fmt`).
- Validation: `okInvite`, `okReply`, `pack`/`unpack`. Links come from untrusted people; only accept the exact expected shape.
- Logic: `tally`, `merge` (replace by case-insensitive name), `runs`, `ics`.
- Views: `onboarding`, `host`, `friend`, `results`, `route` (hash router: `#p=` invite, `#r=` reply).
- Helpers: `fail(msg,id)` shows a validation error, sets `aria-invalid` and focuses the field; `ask()` is a promise-based `<dialog>` confirm (use instead of `confirm()`).
- QR: `QR()` is a dependency-free encoder (byte mode, ECC L, versions 1-20), `qrSvg()` renders it (always dark on white), `scan()` is the camera dialog. `share()` shows the QR under the link. Keep it dependency-free; verify codes decode (e.g. OpenCV `QRCodeDetector`) after touching it.
- Sync: `publish` / `listen` over the ntfy.sh relay (`RELAY`), with SSE.

## Conventions

- Plain modern JS and CSS; terse style matching the existing file. No dependencies or CDNs.
- Always pass user-supplied text through `esc()` before putting it in `innerHTML`.
- Style with the existing CSS variables (`--bg`, `--fg`, `--primary`, ...) so light and dark both work.
- Keep state in `localStorage` under the `huddle.*` prefix, wrapped in `try/catch` (storage may be blocked).
- Mind the relay's message limit: don't publish unchanged data (see `publish`).
- Keep the unslop credit comment in `index.html`.
