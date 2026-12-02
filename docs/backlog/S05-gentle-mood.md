# S05: Gentle mood

- **Status:** Draft
- **Issue:** [#9](https://github.com/adamchapp/Chores/issues/9)
- **Depends on:** S02 (needs a creature, not an egg)

## Story

As a kid, my pet looks a bit sleepy if I haven't done chores for a while and
perks up when I do, so I want to look after it, without ever losing progress.

## Acceptance criteria

1. **Given** no chore has been ticked for the "sleepy" period (open question 1), **then** the pet shows its sleepy look.
2. **When** I tick any chore, **then** the pet is happy again straight away.
3. The pet **never** loses progress or stages, and never looks hurt, sick or upset because of mood.
4. No messages that pressure or guilt the kid (e.g. "Your pet misses you!" notifications or countdowns). See the Children's Code note in `CLAUDE.md`.

## Not in this slice

- Notifications of any kind, more than two moods

## Open questions

1. After how long does the pet get sleepy: 1 day or 2 days without a chore?
2. Should the egg show mood too, or only creatures?
