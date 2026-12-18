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
- **Driver ID** (optional) – small text field next to Driver name. Remembered on the phone like the driver name.
- **Truck Number** (required) – big numeric field under the driver name. Tap chips show the trucks listed in `trucks.txt`; tapping one fills the field. Any other truck number can be typed. Submit is blocked with "Enter the Truck Number." if it is empty. Not remembered between submissions.
- Date & time – shown on screen and captured automatically at submit.
- The 8 checklist items, each with Pass / Fail and optional notes.
- **Comments** (optional) – one large general text box at the very bottom, just above Submit, separate from the per-item notes. Hint: "Anything about the truck or anything else (optional)".

Truck Number and Driver ID appear on the confirmation screen and in "My recent inspections"; Comments appear on the confirmation screen.

Submission fields sent: `_subject` "PTI | <driver> | Truck <number> | <datetime Central> | <n> fail", `_template`, `_captcha`, `submission_id`, `driver`, `Driver ID`, `Truck Number`, `Comments`, `submitted_at`, `submitted_central`, `result`, one field per checklist item, and `payload_json` (keys: submission_id, driver, driver_id, truck_number, comments, submitted_at, submitted_central, pass, fail, unchecked, items[]).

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

**How to edit (Owen/mechanic):** use the **Admin** button in the header (see the Admin PIN section below). The Truck Status tab itself is view-only.

## Files
- `index.html` – the app
- `manifest.webmanifest`, `icons/` – install metadata and icons
- `sw.js` – offline cache
- `trucks.txt` – Truck Status board data (edit on GitHub)
- `.nojekyll` – serve files as-is on GitHub Pages

- **Mileage (odometer)** (required) – added Dec 18, 2026. Number field (digits only) at the top of the checklist, just above "Transmission light". Cleared after each submit. Sent as `Mileage` in the email body and as `mileage` in `payload_json`. The subject format is unchanged.

## Truck Status toggles, notes and admin phones (Dec 18, 2026)
- Each truck card on **Truck Status** has a big switch: green **IN SERVICE**, red **OUT OF SERVICE** (file value `DOWN`). Amber **LIMITED** is shown as-is; tapping it (admin) sets `DOWN`. Toggling keeps the note.
- Under each switch is a short **note** (third field of `trucks.txt`). Admin phones get a text box and **Save** (also saves when leaving the box); newlines and `|` are removed. Other phones see the note as plain text, or nothing if empty.
- Only **admin phones** can change status or notes. Everyone else sees the colors; tapping a switch says "Only admin phones can change truck status."
- **Admin setup** (small link at the bottom of Truck Status): paste a GitHub fine-grained token limited to this repo with Contents: Read and write. The app checks it (read, then a PUT with a deliberately wrong sha, which returns 409 only if writing is allowed and changes nothing). The token is saved only in that phone's localStorage (`pti.adminToken`). **Remove from this phone** deletes it. No token is in the source.
- Saves use `PUT /repos/oroks76/pretrip-inspection/contents/trucks.txt` with the current sha; commit messages like `Truck 24903 -> DOWN (app)` or `Truck 24903 note (app)`. The UI updates right away; on a sha conflict it re-reads and retries once; on failure it rolls back (toggles) or keeps the typed text (notes) and shows an error.
- Admin phones read `trucks.txt` through the GitHub API (instant). Other phones read the Pages copy with a cache-busting query every 60 s while visible (and when returning to the app), so changes arrive within about a minute plus the Pages rebuild. The service worker fetches `trucks.txt` network-first.
- A refresh never overwrites a note an admin is typing or a change being saved.
- On the Inspection tab, OUT (DOWN) truck chips are gray, marked **OUT**, with the number struck through. They stay tappable and never block submit.
- **Photos** (optional, up to 3) – added Dec 18, 2026. A big **📷 Add photo** button just above Comments uses `<input type="file" accept="image/*" capture="environment">`. Thumbnails have an × to remove/retake. Each photo is compressed on the phone to JPEG, max 1600 px on the long side, quality 0.75 (re-encoded at 0.6 if still over 900 KB), so each is well under 1 MB.
  - FormSubmit file delivery (tested Dec 18, 2026): the `/ajax/` endpoint accepts the submission but **drops files**, even with multipart FormData. Files arrive only when posted as multipart FormData to the non-ajax endpoint `https://formsubmit.co/oo.311+pretrip@mail.grokbot.com`. They arrive as **email attachments** with their filenames. Several files must use different field names (`attachment`, `attachment2`, `attachment3`); repeating `attachment` keeps only the last file. The non-ajax endpoint answers with an HTML page (HTTP 200) and allows CORS.
  - Inspections with photos use that multipart endpoint and wait for the result. If it fails, a message is shown and the form (including photos) stays filled for retry. Inspections without photos still use the `/ajax/` JSON endpoint as before.
  - Every submission now also has `Photos` (count) in the email body and `photos` in `payload_json`.

## Admin PIN (Dec 18, 2026)
- A small **Admin** button in the header opens a full-screen Admin screen with a **‹ Back** button.
- The Admin screen asks for a 4-digit PIN on a big keypad. The PIN is **1234**. There is no token setup on any phone.
- The GitHub token that saves truck changes is built into the app **only in encrypted form**: PBKDF2-SHA256 (200,000 iterations, random salt) derives a key from the PIN, and AES-GCM encrypts the token. Only the salt, IV and ciphertext (base64) are in `index.html` (`ADMIN_BLOB`). The plain token is not in the repo.
- A wrong PIN shows "Wrong PIN". The right PIN decrypts the token in the browser.
- **Keep this phone unlocked** (checked by default) stores the decrypted token in that phone's localStorage so the PIN isn't needed again. If unchecked, it is kept only for that browser session (sessionStorage).
- **Lock** clears the stored token on that phone and returns to the PIN screen.
- Once unlocked, the Admin screen shows "This phone can change truck status" and the editable list: each truck's in/out-of-service switch and an optional note box, with the same save, sha-retry and rollback logic.
- The **Truck Status** tab is view-only for everyone: colored badges and notes as plain text. A note on an OUT OF SERVICE truck is shown prominently in a highlighted box under the truck. Notes are optional; there is no required reason prompt.
- The old "Edit statuses (Owen/mechanic)" GitHub link and "Admin setup" link are removed.
- Service worker cache: `pretrip-v6`.
- Security note: a 4-digit PIN has only 10,000 possibilities, so anyone who reads the public page source could try them all offline and recover the token. This is basic security meant to keep drivers from changing statuses, not strong protection. The token can only change contents of this one repository.

### Changing the PIN
Re-encrypt the token with the new PIN and replace `ADMIN_BLOB` in `index.html`. On the box, with the token saved in `/workspace/pretrip-secret/admin-token.txt`:

```
node /workspace/pretrip-secret/encrypt-token.js <new PIN>
```

This writes `/workspace/pretrip-secret/admin-blob.json` (salt, IV, ciphertext only). Put that JSON in `ADMIN_BLOB`, bump the service worker cache, commit and push. Never commit the token itself. Phones that were kept unlocked stay unlocked until they tap Lock, because they already hold the decrypted token.

### Rotating or revoking the token
The token is managed at https://github.com/settings/personal-access-tokens/25182913 (fine-grained, only `oroks76/pretrip-inspection`, Contents: Read and write, expires Dec 18, 2027).
- **Revoke:** delete or revoke it on that page. Admin saves then fail with an error until a new token is built in.
- **Rotate:** create a new fine-grained token with the same scope, save it to `/workspace/pretrip-secret/admin-token.txt`, run the encrypt script with the PIN, replace `ADMIN_BLOB`, bump the cache, push, then revoke the old token. Phones that were kept unlocked still hold the old decrypted token, so they must tap **Lock** and enter the PIN again.
- When the token expires (Dec 18, 2027), rotate it the same way.
