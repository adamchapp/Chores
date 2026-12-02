# S06: Parent edits chores on the kid's device

- **Status:** Draft
- **Issue:** [#10](https://github.com/adamchapp/Chores/issues/10)
- **Depends on:** S01 (S04 if weekly chores can be edited too)

## Story

As a parent, I can change my kid's chore list on their device, protected by a
PIN, so I don't need a developer to change chores.

## Acceptance criteria

1. **Given** I open the parent area, **then** I must enter the parent PIN before I can change anything.
2. **When** I add, rename or remove a chore, **then** the kid's list updates immediately.
3. **Given** I remove a chore the kid already ticked today, **then** the progress it gave is kept.
4. **Given** the app restarts, **then** my changes are still there. The config file is now only the starting list.
5. **Given** the PIN is entered wrongly several times (open question 2), **then** the parent area is locked for a while.

## Not in this slice

- A separate parent device, sync, accounts, chore points/values, approving ticks

## Open questions

1. How is the PIN first set up, and how is it recovered if forgotten?
2. How many wrong attempts before lockout, and for how long?
3. How does a kid get to the parent area without it being tempting (e.g. long-press a small icon)?
