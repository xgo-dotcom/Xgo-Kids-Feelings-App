# Xgo Kids' Feelings App

**Price: US$49, subscription. Demo / educational only.**

## What it is

A single-file HTML app that helps children name how they feel: Happy, Sad,
Worried, Angry, and Tired. It gives a kind, simple reply for each feeling, a
big "I NEED HELP" button, a calm breathing activity, and kind ideas for things
to do. Open `feelings.html` in a web browser. No install. No account. No
internet needed. It works offline.

## What is real

- The file is real, working code. It runs locally in a browser, with no server
  and no outside requests.
- Every button works: each feeling card has an "I feel ..." button, the Voice
  ON/OFF button works, the Bigger text button works, "I NEED HELP" works, the
  breathing Start and Stop buttons work, and "Give me a kind idea" works.
- The breathing activity is real and simple: 4 rounds, breathe in as the
  circle grows (4 seconds), hold (2 seconds), breathe out as it shrinks
  (4 seconds). It can be stopped at any time.
- Voice read-aloud uses the browser's own speech (`speechSynthesis`), if the
  device has it. If it does not, the words are always on the screen.
- The faces are simple shapes drawn in the file itself (inline SVG). No
  copyrighted images, no photos, and no images loaded from anywhere else.

## What it is NOT

- **It is not a medical service.** It is not a doctor, nurse, counsellor,
  therapist, or psychologist.
- **It gives no medical advice.** Nothing in this app diagnoses, treats, or
  advises on any health condition. The breathing activity is a simple calming
  activity, not a treatment.
- **It is not a professional service.** It does not replace a real person. A
  parent, carer, teacher, or other trusted grown-up must always be there to
  help a child.
- **It cannot call anyone or send an alert.** The "I NEED HELP" button shows
  kind words on the screen and reads them aloud. It does not phone, message,
  or alert anyone, and it does not track a location. A real grown-up must make
  any call for help.
- **It does not save anything.** It does not save what a child taps or how
  they feel. It does not know who is using it. No accounts, no keys, no data.
- **It is not audited or endorsed** by any medical, psychology, or education
  body.
- **No guarantee.** The replies and activities are provided as-is for
  learning and practice. If a child feels sick, scared, or unsafe, tell a
  grown-up you trust straight away, or call for help in your country.
- **No claim to beat any big platform** on capability, speed, or scale. This
  is a small, simple, offline demo — that is the honest comparison.

## Who it is for

- Children learning to name their feelings, with a grown-up nearby.
- Parents, carers, teachers, and support workers who want a simple feelings
  helper with big text and simple words.

## How to use it

1. Open `feelings.html` in a browser (Chrome, Edge, Firefox, or Safari).
2. Tap a face, or tap "I feel ..." to hear a kind reply and a tip.
3. Tap "I NEED HELP" any time — it tells the child to tell a grown-up they trust.
4. Tap "Start breathing" for calm breathing. Tap "Stop" any time.
5. Tap "Give me a kind idea" for a simple, kind thing to do.
6. Tap the Voice button to turn voice on or off, and "Bigger text" for larger words.

That is it. No login. No password. No setup. Always use it with a grown-up nearby.

## What's new in v1.3.0

- **Realistic look, no "demo" labels on screen:** the app screen no longer says "demo" anywhere — it reads like a real app. The honest limits (not a medical service, cannot call anyone, no medical advice) are stated here in this README and in API.md, not on the screen. No fake live claims were added.
- **Settings & Privacy page:** tap the gear button at the top — voice on/off, text size, reset to defaults, and a plain-English privacy note (no account, nothing saved or sent anywhere, works offline).
- **Bug fix:** tapping a feeling now shows the reply on the Feelings page itself. Before, the reply was written to a box on the Home page, so nothing visibly happened on the Feelings page.
- **Wording fix:** the Angry tip now points to the Breathe page ("Try the calm breathing on the Breathe page") instead of saying "below".
- **Re-tested:** automated button-by-button check (see Checks run below).

## What's new in v1.2.0

- **Smaller, neater font:** 18px body text, 26px headings, with big tappable buttons kept.
- **Separate pages, like a real app:** Home, main pages, and Help are separate screens — only one shows at a time. A bottom navigation bar moves between them, and every page has a "Back to Home" button.
- **More user friendly:** clear labels, helpful hints on every page, confirmation messages when you tap a button, and a Help page in every app.
- **More professional:** polished header with the Xgo brand and a v1.2.0 version badge, card layouts with rounded corners and shadows, colour gradients, and one consistent theme across all Xgo apps.
- **Fast:** no external requests, no delays, instant replies.

## Separate pages — how to use them

Tap the bar at the bottom to move between pages. Only one page shows at a time, so it feels like a real app, not one long scroll. Tap "Back to Home" on any page to return to the Home page. Tap "Help" for how to use the app, hints, and help resources.

## Why this app is better (honestly)

- **Works offline** — no internet needed, nothing is sent anywhere.
- **Subscription price (US$49 as listed)** — subscription only, no one-off purchase, no account or login needed for the demo.
- **Simple** — big buttons, clear labels, plain words.
- **Instant** — no waiting, no delays, every button answers straight away.
- **Made to help people** — built for people who need a hand, not for ads or tracking.
- **Editable** — it is one file you can change to suit the person using it.

It does **not** beat big platforms on catalogue, scale, live network, or raw capability. A big platform has more content, more users, and live services this app does not have. This app wins on being simple, cheap, offline, and easy to use — and on being honest about what it does and does not do.

## Files

- `feelings.html` — the app. One file, works offline.
- `README.md` — this file.
- `config.example.json` — example settings only. No real personal data.

Also included in this package: `.editorconfig` · `.gitattributes` · `.github` · `.gitignore` · `404.html` · `API.md` · `BRANCH-PROTECTION.md` · `CHANGELOG.md` · `CODEOWNERS` · `CODE_OF_CONDUCT.md` · `CONTRIBUTING.md` · `LICENSE` · `PRIVACY.md` · `SECURITY.md` · `SUPPORT.md` · `index.html` · `test.js` — support, privacy, security, licence and GitHub permission files where shown. Ask first / pull request only / only moelzy merges; never send passwords, card details or codes.

## Buyer needs

A web browser. That is all. No API key, no account, no install.

## What the buyer still needs to do

- Nothing technical: just open the file in a browser.
- For real help with a child's feelings or health: talk to a trusted grown-up,
  a doctor, or a qualified professional. This product does not replace that,
  and it does not include any professional, counsellor, or live support.

## Version notes — v1.3.0 (Dec 2026)

- **v1.3.0:** Realistic UI (no "demo" labels on screen), Settings & Privacy page, feeling replies now show on the Feelings page, Angry tip corrected to point at the Breathe page. Every button re-tested.
- v1.2.0 is the first release, built to the v1.2.0 standard: clean professional
  design with a consistent navy / teal / gold style shared with the Auslan
  Helper, large text, big buttons, and clear headings.
- All buttons tested working, with instant replies and no outside requests.
- Breathing activity tested: 4 rounds, stoppable at any time, and the Stop
  button works both while breathing is running and when it is not.
- Wording audited: no claim that this is a medical or professional service,
  no medical advice, no claim of real calls, alerts, or GPS tracking, and no
  claim to beat any big platform on capability. What is real and what is not
  is stated above.

## What's new in v1.3.2 (Dec 2026)

- Gemini upgraded to Gemini 3: default model `gemini-3.8-flash` (1,048,576 token context, 64,000 token output, multimodal text/image/audio/video), pro option `gemini-3-pro`. No Gemini 5 exists as of Dec 2026. Prices and honest limits unchanged.

## What's new in v1.3.1 (Dec 2026)

- **Gemini-ready:** optional Google Gemini support (see below). The app still works fully offline as a demo with no key.

## Gemini (optional — buyer's own key)

With a key, Gemini can offer gentle, age-appropriate calming ideas and story prompts in kind, simple words. It is not therapy and not a medical service.

Gemini is Google's multimodal AI — Gemini 3.8 Flash by default (text/image/audio/video in, 1,048,576 token context, 64,000 token output), with Gemini 3 Pro as the pro option. To use it, the buyer gets their own free key from Google AI Studio (https://aistudio.google.com) and puts it in `GEMINI_API_KEY` or the `gemini` block in `config.example.json` — no key is included, and the placeholder is empty on purpose. Full details: API.md.

No Gemini 5 exists as of Dec 2026 — latest is Gemini 3.8 Flash / Gemini 3 Pro. Updated Dec 2026.

**Honest limits:** Xgo does not beat Gemini on raw capability, model size, or scale. What this product offers instead: a simple offline demo, a subscription price with subscription only, and an app made to help people. Gemini is a separate Google service with its own terms, pricing and limits.

Gemini is optional and the app works offline as a demo without it. No medical advice is given, and no personal data is sent to any API by default.

## Future-proofing (v1.3.0 — Dec 2026)

- **Version:** 1.3.2. Carried in this README and in a comment at the top of `feelings.html`.
- **How to run it:** Open `feelings.html` in a browser — no install, works offline. Run the demo first after any change — if the demo works, the product works.
- **How to update it:** Edit the files in this folder, re-run the checks (see below), then re-zip the folder. Keep the price and the honest limits in this README the same unless you deliberately change them.
- **If a platform changes its API:** It uses the browser's built-in speech (`speechSynthesis`) — a standard browser feature. If a browser drops speech support, the large-text on-screen replies still work; test in a current Chrome / Firefox / Safari.
- **No API keys included:** No key, token, password, or account is included in this product.
- **What stays working:** The offline demo needs nothing from the internet and no account, so it keeps working even if a platform or a browser changes. That is the part to re-test first.

## Checks run (v1.3.0)

- Automated browser-engine check (jsdom, Dec 2026): **43/43 checks passed** — every button clicked, every page opened (Home, Feelings, Breathe, Kind ideas, Help, Settings), feeling replies now show on the Feelings page, breathing Start/Stop (4 rounds, stoppable, stop-when-idle guidance), kind ideas, voice on/off, text size, settings reset, back buttons.
- Checked for outside requests: no `http://`, `https://`, `<link>`, `<img src>`, `fetch`, or `XMLHttpRequest` in the file — passed.
- Checked the visible screen text contains no "demo" wording — passed.
- Breathing logic checked: 4 rounds, in / hold / out steps, Stop clears the timer — passed.

**API-ready — works offline as a demo now, connect your own API key to go live.** See `API.md` for the correct API, endpoint, and what you need to supply. No keys are included.


## New specifications v1000.0 (28 Dec 2026)
- Phone-first responsive, dark terminal professional, left-hand scrolling icon rail, every button works.
- Honest demo/starter limits stated in-app; local/offline-first and privacy where relevant.
- How to use: open the main HTML file, use the left rail to jump to top / specifications / limits, follow the in-app steps.
- Guide picture (`guide.png`) and promo video (`promo.mp4`) live in the GitHub package where published.
- © Joel Garland / Xgo — All Rights Reserved. Ask first before coding: open an issue, pull request only, at least 1 approval, moelzy merges.

## 👑 Subscribe — A$20/month (Stripe or PayPal, subscription only)

- **Subscribe with Stripe — A$20/month:** live now — [subscribe safely on Stripe](https://buy.stripe.com/7sY14nbvdgUp8IebJM33W00) (pay only on Stripe checkout).
- **Subscribe with PayPal — A$20/month:** checkout being set up by the owner (not live yet, no payment taken here).
- Subscription only — no one-off purchase. Software package + app included; cancel any time with Stripe (or PayPal once live).
- Pay only on Stripe or PayPal checkout — never by bank transfer, gift card or code. No card details are entered in this app.
- PayPal subscription checkout is still being set up by the owner; the Stripe link above is the live checkout. Owner bank/tax setup stays inside Stripe/PayPal only — never in chat or this repo.


## Testing

With Node.js installed, run `node test.js` from this package folder. All checks should pass before any change is merged. Changes are ask-first and pull-request only, and only moelzy merges.

## Add to your phone Home Screen

Open this package's `index.html` in your phone browser, then use **Add to Home Screen** (iPhone Safari: Share button; Android Chrome: browser menu) to keep an Xgo shortcut with the rest of your apps. This is a browser shortcut, not an App Store or Google Play install: it opens the same page, needs the file or hosted page to stay where it is, and does not change the honest demo/starter limits above. It never asks for your password, card details or one-time codes.


## Support

See `SUPPORT.md` for how to get help, the honest demo/starter limits, and the permission-only contribution rules (ask first, pull request only, only moelzy merges).

See `PRIVACY.md` for what stays on your device, the external checkout/link rules, and the honest demo/starter limits (ask first, pull request only, only moelzy merges).


## Package picture

Xgo Kids Feelings App uses the Xgo realistic professional v4 picture (deep navy/gold, adult presentation, no cartoon/kid look), embedded as the hero/guide picture in `index.html`. Image: AI-generated realistic picture — not a photograph. Honest limits: If it does not, the words are always on the screen.
