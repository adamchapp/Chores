# Decisions log

Product and technical decisions, newest first. Significant technical choices
also get an ADR once there's code to apply them to.

## 2026-12-02: Android app built with Expo

**Decision:** The kid's app is built with **Expo (React Native, TypeScript)**.
Chosen over a PWA (less app-like, browser storage can be cleared) and native
Kotlin (Android only). Rationale, accepted costs and follow-ups are in
[D01](D01-android-tech-choice.md). An ADR is written alongside the first code.

**Still to decide when S01 needs it:** how the app is installed on the kid's
phone (sideloaded APK or Play Store internal testing), and cloud or local builds.

## 2026-12-02: Requirements interview (reset to incremental delivery)

| Topic | Decision |
|---|---|
| Delivery approach | Small vertical slices, one PR each. No technical decision until a slice needs it, and the product owner makes it. |
| First users | Our own family, before anyone else. |
| Kids | Readers aged 9+. Normal text is fine. |
| Devices | Each kid on their own **Android** phone or tablet. A parent device comes later. |
| First slice | The **game hook**, on the kid's device only. No backend, accounts or sync. |
| The hook | A **pet that grows** through distinct **stages** (egg → hatchling → …). |
| First big moment | The egg hatches after **about 3 days** of chores. |
| Neglect | **Gentle mood only:** the pet can look sleepy or bored if ignored, but never loses progress or gets hurt. |
| Chores | **Daily** chores in slice 1, **weekly** chores in a later slice. |
| Daily reset | **Midnight**, device local time. |
| Chore list (early slices) | A **config file** edited by the developer. Parent editing comes in S06. |
| Ticking a chore | **Trust:** rewarded immediately. Parent checking comes later. |
| Art | **Decent art from the start.** The art task A01 comes before hatching (S02). |
| Backlog | Markdown specs in `docs/backlog/` plus a GitHub issue per slice. |
| Previous setup (PR #1) | Closed without merging. The branch `ccr-b63198bc-3ar6l2` is kept for reference only. |

## 2026-11-04: Initial planning

Recorded in `docs/PLAN.md` (now the long-term vision): families with kids,
public product eventually, UK first, one-off purchase, free tier of 2 kids.
Second guardian, real-life rewards and photo scanning are not in v1. Store
wrapping comes later.
