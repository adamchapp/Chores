# Backlog

The product is built as a sequence of small **vertical slices**. Each slice is
a thin feature that works end to end, can be used by the family, and fits in
one branch and one PR.

`docs/PLAN.md` is the long-term vision. This folder is what we actually build,
in order.

## Slices

| # | Slice | Issue | Depends on | Status |
|---|---|---|---|---|
| D01 | [Decide how to build the Android app](D01-android-tech-choice.md) | [#3](https://github.com/adamchapp/Chores/issues/3) | — | Open decision |
| [S01](S01-egg-and-daily-chores.md) | Egg + daily chores | [#4](https://github.com/adamchapp/Chores/issues/4) | D01 | Draft (needs D01 + answers to its open questions) |
| [A01](A01-pet-art.md) | Pet art: egg, hatchling and later stages | [#5](https://github.com/adamchapp/Chores/issues/5) | — | Needed before S02 |
| [S02](S02-hatching.md) | Hatching | [#6](https://github.com/adamchapp/Chores/issues/6) | S01, A01 | Draft |
| [S03](S03-growth-stages.md) | Growth stages | [#7](https://github.com/adamchapp/Chores/issues/7) | S02 | Draft |
| [S04](S04-weekly-chores.md) | Weekly chores | [#8](https://github.com/adamchapp/Chores/issues/8) | S01 | Draft |
| [S05](S05-gentle-mood.md) | Gentle mood | [#9](https://github.com/adamchapp/Chores/issues/9) | S02 | Draft |
| [S06](S06-parent-edits-chores.md) | Parent edits chores on the kid's device (PIN) | [#10](https://github.com/adamchapp/Chores/issues/10) | S01 | Draft |

**Later, to be split into slices when we get there:** the parent's own device
(sync, backend, accounts), parent approval/undo, more than one kid, points and
leaderboard, team boss, photo proof, notifications, payments, public launch and
compliance.

## Status meanings

- **Draft:** the story is agreed, but the details (numbers, edge cases) still need confirming.
- **Ready:** acceptance criteria are confirmed, open questions are answered, and the tech it needs is decided.
- **In progress → Done:** done means every acceptance criterion passes, it's merged, and it's been tried on the real device.

## Writing a slice

Copy [`_template.md`](_template.md). Keep slices small: if the acceptance
criteria grow past about 6, or "Not in this slice" is doing a lot of work,
split it. Questions go in **Open questions** until answered. Answers move into
the acceptance criteria and, if they're decisions, into
[`decisions.md`](decisions.md).

## Who it's for (for now)

Our own family: kids aged 9 and over, each on their own Android phone or
tablet. A parent device comes later.
