# Privacy Policy — CSE Hero

**Effective date:** 2026-05-27
**Owner:** North Coast Studio
**Contact:** ynnossence@gmail.com

CSE Hero ("the app") is a study app for the Philippine Civil Service Examination. We are committed to protecting your privacy. This policy explains what data the app collects, how it is used, and your choices.

## TL;DR

- The app stores all gameplay data **on your device only**.
- We do not require an account.
- We do not collect names, emails, phone numbers, contacts, photos, or precise location.
- The app shows banner ads on browse screens (Home, Quest Map, Profile, Shop, Inventory, Mock Exam) via Google AdMob. Quizzes and Results are ad-free. AdMob collects a Google-assigned Advertising ID and coarse device info to serve ads; you can reset or limit it from your device's Ad settings.
- Other network calls: (a) optional question-pack updates from a public GitHub URL and (b) optional crash reports if a Sentry DSN is configured at build time.
- We do not sell your data and we never tie ads to any account, because we do not have accounts.

## What stays on your device

The following is saved locally via your device's storage (AsyncStorage / SQLite) and never leaves the device:

- The display name you type at onboarding.
- Your chosen exam level (Professional or Sub-Professional) and hero class.
- Quiz progress: streak, XP, level, gold, gems, inventory, owned skins, achievements, per-subject scores, mastery, completion history.
- Daily-spin and daily-mission state.

You can wipe this at any time by uninstalling the app or by tapping **Reset progress** in Profile (if/when that setting ships).

## Data we send over the network

CSE Hero is designed to be playable fully offline after the first launch. The outbound network calls are:

1. **Banner advertising via Google AdMob.** Banner ads load on six browse screens: Home, Quest Map, Profile, Shop, Inventory, and the Mock Exam intro. Quizzes and the Results screen never load ads. AdMob collects:
   - your device's **Advertising ID** (a Google-assigned, user-resettable identifier — not your name or any account)
   - **coarse device information** (model, OS version, language, IP-derived approximate region)
   - **ad interaction events** (impression, click) tied to the Advertising ID only

   AdMob uses this to serve and measure ads. You can reset the Advertising ID, opt out of personalized ads, or limit ad tracking entirely from your device's system Ad settings (Android: Settings → Privacy → Ads; iOS: Settings → Privacy → Tracking). Resetting limits how Google can profile but does not stop banner ads from loading. The full AdMob policy is at https://policies.google.com/technologies/ads.

2. **Question pack sync (optional).** On boot the app may fetch `manifest.json` and `pack-v1.json` from a public GitHub Raw URL (`extra.packBaseUrl` in `app.json`). The request contains no user data, only the app version. If the URL still contains the `OWNER/REPO` placeholder, the sync is skipped entirely.

3. **Crash reports (opt-in).** If a Sentry DSN is configured at build time (`EXPO_PUBLIC_SENTRY_DSN`), uncaught render errors and JS exceptions are sent to Sentry along with the stack trace, the device OS version, and a randomly generated install ID. Reports never include your name, your answers, or your inventory state.

If you have not opted in to crash reporting and the dev hasn't bound a Sentry DSN, the only outbound traffic is AdMob impressions and the optional question-pack check.

## Data we do NOT collect

- Real name, email, phone number, government ID, exam application data.
- Contacts, calendar, microphone, camera, photos, GPS / location.
- Advertising identifiers (no IDFA / GAID).
- Network identifiers beyond a generic OS-level User-Agent.

The Android manifest explicitly blocks `ACCESS_FINE_LOCATION`, `ACCESS_COARSE_LOCATION`, `RECORD_AUDIO`, `CAMERA`, `READ_EXTERNAL_STORAGE`, and `WRITE_EXTERNAL_STORAGE` (see `app.json` `android.blockedPermissions`). iOS declares no encryption use (`ITSAppUsesNonExemptEncryption = false`).

## Children

CSE Hero is rated for users 13+. We do not knowingly collect data from children under 13. If you believe a child under 13 has submitted personal information, contact us and we will delete it on request — though in most cases the app has nothing to delete because nothing was sent.

## Third parties

- **Google AdMob** — serves the banner ads on browse screens and collects the data described above. Their policy: https://policies.google.com/privacy
- **GitHub** — serves the optional question-pack files. Their privacy policy: https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement
- **Sentry (only if enabled)** — receives crash reports. Their policy: https://sentry.io/privacy/
- **Expo** — runtime infrastructure (Expo Go during development, OTA Update channel in production). Their policy: https://expo.dev/privacy

Apple and Google may collect installation and crash data through their own platform services (App Store, Play Console). Those collections are governed by Apple's and Google's privacy policies, not ours.

## Your rights

Because we don't hold any of your data on our servers, there is nothing for us to look up, export, or delete. Uninstalling the app removes every record of your play.

If you have configured crash reporting and would like a specific report deleted, email us with the timestamp; we can look up by install ID and remove the event from Sentry.

## Changes

We may update this policy. The "Effective date" at the top will reflect the latest revision. Material changes (new data collection categories) will be surfaced in the app on next launch.

## Contact

Questions? Email ynnossence@gmail.com or open an issue at https://github.com/baguiosfinest/cse-hero-privacy.
