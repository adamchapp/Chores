# S02: Hatching

- **Status:** Draft
- **Issue:** [#6](https://github.com/adamchapp/Chores/issues/6)
- **Depends on:** S01, A01

## Story

As a kid, when I've done enough chores my egg hatches with a celebration, so
I feel rewarded for keeping going.

## Acceptance criteria

1. **Given** the egg's progress reaches the hatch threshold (from S01), **when** I'm in the app, **then** a short hatching celebration plays.
2. **Given** the threshold was reached while the app was closed, **when** I next open it, **then** the celebration plays then (it's never skipped).
3. **Given** the egg has hatched, **then** I see the hatchling from then on, and the celebration never plays again.
4. **Given** the egg has hatched, **then** chores keep adding progress, now towards the next stage (shown, but evolving is S03).

## Not in this slice

- Evolving past the hatchling (S03), mood (S05), naming the pet, sounds or haptics (unless trivial)

## Open questions

1. Should the kid tap the egg to hatch it (more interactive), or does it hatch automatically?
2. Does the kid name the pet at hatching? (Could be its own small slice.)
