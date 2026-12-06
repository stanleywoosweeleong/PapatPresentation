# FindMyTree briefing

Slides for the FindMyTree pilot briefing: 16 slides in English, Bahasa Malaysia and 中文, timed for a 15-minute slot with a live test. Each topic slide is followed by an optional "inside the app" slide with real FindMyTree screens (demo data).

- **Online:** https://stanleywoosweeleong.github.io/PapatPresentation/ (installable to a phone's home screen; works offline after the first visit)
- **The app:** https://stanleywoosweeleong.github.io/findmytree/static/
- `index.html`: the presentation app (logo, QR codes and fonts are built in)
- `shots/`: app screenshots in English, Bahasa Malaysia and 中文 (`<topic>-<en|ms|zh>-<n>.jpg`); the slides show the set matching the chosen language
- `icons/`, `manifest.webmanifest`, `sw.js`: make the talk installable and available offline. The talk has its own icon (a gold presentation screen, `icons/talk-icon.svg`) so it is not mistaken for the FindMyTree app on a home screen
- `speaker-script.md`: timing table and speaker notes for every slide

Built on the presenting app from [SharingEvent](https://github.com/stanleywoosweeleong/SharingEvent).

## Before the live test

1. On the staff phone, sign in to FindMyTree as an administrator, tap **Turn on** when FindMyTree offers notifications (Settings → Notifications should say they are on). Send one test report and check that the alert arrives.
2. Keep the phone unlocked with the sound on.
3. Administrators are alerted for reports **without a council**, so the volunteer should report a tree marked **Community recorded**.
4. Afterwards, resolve the demo reports and hide any test tree.

## Presenting: two options

### Option A · Windows laptop
1. Connect the projector, press **Win + P** and choose **Extend**.
2. Open the talk in Chrome or Edge and drag the window to the projector screen.
3. Press **P** for Projector Mode, then **S** for the presenter window and keep it on the laptop (current and next slide, notes, 15-minute pace timer).
4. To present without internet, open the talk once beforehand, or download this repository (Code → Download ZIP) and open `index.html` from the unzipped folder. The live test itself needs a signal on both phones.

### Option B · Phone only
1. Open the talk on the phone, **Add to Home Screen**, set the language and tap **Save offline** (saves every screenshot in all three languages).
2. Connect the phone to the projector with an HDMI adapter or screen mirroring.
3. Turn the phone sideways and tap **▶ Present**. Tap the right side for next, the left side to go back, or swipe. Tap the top edge for the control bar.

| Key (laptop) | Action |
|---|---|
| → Space PgDn / ← PgUp | Next / previous slide (wireless clickers work) |
| Shift + → / Shift + ← | Skip the optional screenshot slides |
| P | Projector Mode |
| S | Presenter window: current and next slide, notes, pace timer |
| B / W | Black / white screen |
| L | Laser pointer |
| C | Screen check |
| G | All slides |
| N | Notes under the slide (rehearsal) |
| T | Bright room / dark room |
| ? | All shortcuts |

## Editing

The slide text is in `index.html`, in the `SLIDES` list (each text has `en`, `ms` and `zh`). The Malay and Chinese wording was drafted by machine: please have native speakers check it.

Costs on the cost slide follow the costing paper given to the institution ("FindMyTree for PAPAT — costs to plan for"): Supabase Pro, storage growth, a web address, a paid map provider and app store listings, plus a 25% contingency, at RM 4.3 to the US dollar. Prices were current in December 2026; check supabase.com/pricing before quoting a budget.
