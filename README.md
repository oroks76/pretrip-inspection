# Pre-Trip Inspection (standalone PWA)

A simple, installable web app for truck drivers to do the 8-item pre-trip inspection on their phone.
Separate project from the YMS mockup (`oroks76/yms-mockup`).

Live: https://oroks76.github.io/pretrip-inspection/

## What it does
- One screen: driver name (remembered on the device), current date/time shown and captured at submit, and the 8 items:
  Transmission light (off = pass), Windshield wipers working, Tires good, Windows good, Mirrors good, Heater working, Engine oil level, Transmission fluid level.
- Big Pass / Fail buttons (72 px tall, glove-friendly) and an optional notes box per item ("Describe the problem" when failed).
- Dark, high-contrast theme with large text; no login.
- Confirmation screen after submit, with "Start new inspection".
- "My recent inspections" list stored on the phone (localStorage).
- Works offline (service worker caches the app). Offline submissions are queued on the phone and sent automatically when back online, using a unique submission id so nothing is sent twice (only applies when sending is enabled).
- Footer: "Reports go out at 7:00 AM and 1:00 PM Central".

## Form fields
- **Driver name** (required) – remembered on the phone between inspections.
- **Truck Number** (required) – big numeric field under the driver name. Tap chips show the trucks listed in `trucks.txt`; tapping one fills the field. Any other truck number can be typed. Submit is blocked with "Enter the Truck Number." if it is empty. Not remembered between submissions.
- Date & time – shown on screen and captured automatically at submit.
- The 8 checklist items, each with Pass / Fail and optional notes.
- **Fixed By** (optional) – name of the person who repaired/fixed the truck, placed after the 8 items. Hint: "Leave blank if no repair was needed".
- **Comments** (optional) – one large general text box at the very bottom, just above Submit, separate from the per-item notes. Hint: "Anything about the truck or anything else (optional)".

Both Truck Number and Fixed By appear on the confirmation screen and in "My recent inspections"; Comments appear on the confirmation screen.

Submission fields sent: `_subject` "PTI | <driver> | Truck <number> | <datetime Central> | <n> fail", `_template`, `_captcha`, `submission_id`, `driver`, `Truck Number`, `Fixed By`, `Comments`, `submitted_at`, `submitted_central`, `result`, one field per checklist item, and `payload_json` (keys: submission_id, driver, truck_number, fixed_by, comments, submitted_at, submitted_central, pass, fail, unchecked, items[]).

## Install on a phone home screen
- **Android (Chrome):** open the live link, tap the three-dot menu, then **Install app** (or **Add to Home screen**).
- **iPhone (Safari):** open the live link, tap the **Share** button, then **Add to Home Screen**, then **Add**.

## Sending
Two settings at the top of the script in `index.html`:

```js
const SUBMIT_MODE = 'formsubmit';
const SUBMIT_ENDPOINT = 'https://formsubmit.co/ajax/oo.311+pretrip@mail.grokbot.com';
```

- `formsubmit` (current): each submitted inspection is POSTed as JSON to `SUBMIT_ENDPOINT`, a FormSubmit address that delivers to the bot's own collection inbox (`oo.311+pretrip@…`), **not** the owner's inbox. Each email has `_subject` "PTI | <driver> | <datetime Central> | <n> fail", `_template` table, `_captcha` false, `submission_id`, driver, submitted_at (ISO) and Central time, result summary, one field per item ("PASS", "FAIL - notes" or "not marked"), and a machine-readable `payload_json` field with the full submission ({submission_id, driver, submitted_at, items: [{name, result, notes}]}).
- `hold`: save on the phone only; nothing is posted.

Reliability: the inspection is saved on the phone before sending. If the phone is offline or the network fails, it stays queued and is sent automatically when back online (checked on submit, on reconnect, and when the app comes back to the foreground). Each submission has a unique `submission_id`. FormSubmit can take 30-60 s to answer, so the app waits up to 90 s and shows the confirmation right away ("Sending…", then the result). To avoid duplicates, a send that times out after 90 s, or that the server rejects, is **not** retried automatically; it stays on the phone marked "send not confirmed". Only network errors are retried. Confirmation when sent: "Sent ✓ — included in the next report (7:00 AM / 1:00 PM Central)".

## Digest
Digest: a scheduled job at 7:00 AM and 1:00 PM Central collects all inspections received since the last digest, groups them by driver, and emails one report to the owner. The app itself does not send digests; it only delivers each inspection to the collection inbox. Drivers start around 6 AM, so the 7 AM digest catches the morning wave.

## Truck Status board
A second tab, **Truck Status**, next to **Inspection** at the top of the app. It shows one big color-coded row per truck: red = DOWN, amber = LIMITED, green = IN SERVICE, with "Updated <time>" at the top. If no trucks are listed it says "No truck statuses posted yet".

The data is the plain text file `trucks.txt` in the repo root. Format, one truck per line, parts separated by `|`:

```
truck number | STATUS | note
```

- `DOWN` (red): truck is out of service, e.g. `# 12 | DOWN | until Friday`
- `LIMITED` (amber): usable but has a problem, e.g. `# 3 | LIMITED | no heater`
- `IN SERVICE` (green): back in service / OK, e.g. `# 7 | IN SERVICE | back in service 12/18`
- The note is optional and may be left blank. If the status is blank or missing, the truck shows as IN SERVICE.
- Lines starting with `#` are comments and are not shown.

The app loads `trucks.txt` from the network when it opens, every 5 minutes while open, and when the Truck Status tab is opened or the app comes back to the foreground. Offline, it shows the last copy it loaded, labeled "offline — last update <time>".

**How to edit (Owen/mechanic):** at the bottom of the Truck Status tab tap **Edit statuses (Owen/mechanic)**, which opens https://github.com/oroks76/pretrip-inspection/edit/main/trucks.txt in GitHub's editor (works on a phone). Edit the lines, tap **Commit changes**; the board updates in about a minute. No PIN is needed because GitHub sign-in protects editing (you must be signed in to GitHub as the repo owner).

## Files
- `index.html` – the app
- `manifest.webmanifest`, `icons/` – install metadata and icons
- `sw.js` – offline cache
- `trucks.txt` – Truck Status board data (edit on GitHub)
- `.nojekyll` – serve files as-is on GitHub Pages
