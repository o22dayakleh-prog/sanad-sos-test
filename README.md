# Sanad SOS — Code Capsule 2.0.1

## What this is
A transparent, local-first **web prototype** for demonstrating an SOS flow, requesting the browser's location permission, maintaining a small local contact list, and preparing a message for the user's manual sharing.

## Included
- `index.html` — Arabic/English responsive prototype.
- `manifest.webmanifest` — PWA manifest.
- `sw.js` — basic same-origin service worker cache.
- `README.md` — this guide.

## Important limitations — do not represent this as a live emergency product
- It does **not** send SMS automatically, call emergency services, or notify saved contacts.
- It does **not** provide reliable background tracking, crash/fall detection, or rescue dispatch.
- The 60-second timer is a user-interface cancellation window only. On expiry, the app displays a manual Share action; it does not send anything.
- Contacts and test history are stored in this browser's local storage only. They are not encrypted, backed up, synced, or guaranteed to survive browser data clearing.
- Location is requested with the browser geolocation API and depends on user permission, HTTPS, device settings, and availability.
- A service worker/PWA requires HTTPS (or localhost for development). Opening the HTML as a local file will not provide normal PWA installation/offline behavior.

## Run
1. Extract the ZIP.
2. Host the files on an HTTPS static host (or use localhost during development).
3. Open `index.html` in a supported browser.
4. Test with dummy data only. Grant location permission only if you wish to test it.
5. Confirm the page loads offline after its first successful online load.

## Manual safety test
- Start SOS and deny location permission: the app must remain honest that location is unavailable.
- Start SOS, then cancel: timer stops and no message is sent.
- Let the timer expire: a Share button appears; no automatic sending occurs.
- Add a valid international number such as `+9639XXXXXXXX`; reload and confirm it remains locally.
- Try an invalid number and duplicate number; both should be rejected.
- Clear history and location; confirm only the intended local display/data is cleared.

## Next production steps
A real Android release needs a proper native app architecture, verified authentication, secure backend, server-side authorization, privacy policy, consent and permission UX, tested notification/SMS provider integration where legally available, abuse prevention, monitoring, and independent safety/security testing. None of those are supplied by this ZIP.
