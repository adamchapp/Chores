# D01: Decide how to build the Android app

- **Status:** Open decision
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

## Leaning

Expo. The trade-offs are explained to the product owner before committing.

## Decision

_To be recorded here and as an ADR._
