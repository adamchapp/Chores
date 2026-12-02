# D01: Decide how to build the Android app

- **Status:** Decided (2026-12-02): **Expo**
- **Issue:** [#3](https://github.com/adamchapp/Chores/issues/3)
- **Blocks:** S01

## Question

How do we build the kid's app for Android? This decides the language,
tooling, how the app gets onto the kid's device, and how it's tested.

## Options

| | Expo (React Native) | PWA (web app) | Native Kotlin |
|---|---|---|---|
| What it is | A real Android app written in TypeScript/React | A website installed to the home screen from Chrome | A real Android app written in Kotlin |
| Getting it onto the device | Expo Go during development; an APK you install directly (or the Play Store) for real use | Open a URL, then "Add to home screen" | APK or Play Store |
| Updates | App rebuild, or over-the-air updates for code-only changes | Instant on next open | App rebuild |
| Animation feel | Native, smooth | Good (CSS, Lottie) | Best |
| Data stored on the device | Reliable app storage | Browser storage, which can be cleared unless marked persistent | Reliable app storage |
| iPhone / parent device later | Same code (iOS build needs an Apple developer account) | Same code | Rewrite |
| Main costs | Build and install tooling, Expo SDK upgrades, harder end-to-end testing | Less "app-like", storage caveat | Android only, separate skills |

## Decision

**Expo (React Native, TypeScript)**, decided by the product owner on 2026-12-02
after reviewing the costs below. An ADR is written alongside the first code
(S01).

### Why

- A real Android app for the kids: proper home-screen icon, smooth native animation, reliable on-device storage (important while progress lives only on the device).
- The same code can later serve iPhones and the parent device.
- TypeScript and React, so skills carry over from web work.

### Costs accepted

- **One-off setup**, roughly a day: the Expo toolchain, a build (EAS Build in the cloud, or locally with the Android SDK), and installing on the kid's device.
- **Ongoing:** Expo SDK upgrades a few times a year. Native changes need a rebuild and reinstall; code-only changes can go over the air (EAS Update).
- **Testing:** unit and component tests with Jest are easy. End-to-end on a device or emulator needs extra setup.
- **Later:** iPhone builds need an Apple developer account ($99/year).

### Follow-ups (decide when S01 needs them, not before)

1. **How the app gets onto the kid's phone:** sideloaded APK (free; check Google's developer verification rules for sideloading at the time), or Play Store internal testing ($25 one-off developer account).
2. **Builds:** EAS Build (cloud, free tier) or local builds with the Android SDK.
3. **Libraries** (storage, animation, testing): proposed in S01's plan and approved before use, as `CLAUDE.md` requires.
