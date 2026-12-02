# S01: Egg + daily chores

- **Status:** Draft (ready once D01 is decided and the open questions are answered)
- **Issue:** [#4](https://github.com/adamchapp/Chores/issues/4)
- **Depends on:** D01

## Story

As a kid, I can see my egg and today's chores and tick them off, so I can
watch my egg getting closer to hatching.

## Acceptance criteria

1. **Given** I open the app, **then** I see my egg, how close it is to hatching, and today's chores.
2. **When** I tick a chore, **then** it shows as done and the egg's progress goes up straight away.
3. **Given** I've ticked a chore today, **when** I untick and tick it again, **then** progress only counts it once.
4. **Given** it's past midnight (device time), **when** I look at the app, **then** every chore shows as not done again, and the egg keeps all its progress.
5. **Given** I close or restart the app (or the phone), **when** I reopen it, **then** today's ticks and the egg's progress are unchanged.
6. **Given** the chore list in the config file changes, **when** the app is rebuilt and installed, **then** the new list shows and the egg's progress is kept.

## Not in this slice

- Hatching or any change to the egg beyond its progress (S02)
- Weekly chores (S04)
- Pet mood (S05)
- Editing chores in the app (S06)
- Final art (A01). A placeholder egg is fine.
- Parent features, accounts, sync, more than one kid, notifications, sounds

## Open questions

1. **Progress rule.** Proposal: each ticked chore adds 1 point, at most 3 points count per day, and the egg needs 9 points. So the earliest hatch is day 3, and a kid who does fewer chores gets there a bit later. Do you agree, or would you prefer "hatch after 3 days with at least one chore"?
2. **Showing progress.** A bar under the egg, cracks appearing on the egg, or both? (Cracks need art, so they depend on A01.)
3. **Your daily chores.** What are the real chores for the config file, roughly 3–6 of them?
4. **Unticking.** Should a kid be able to untick a chore at all (e.g. ticked by mistake)? If yes, does progress go back down?

## Notes

- All data stays on the device. Nothing leaves the phone in this slice.
- Use the device's local time zone. Time zone changes are out of scope.
