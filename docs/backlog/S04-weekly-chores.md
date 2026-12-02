# S04: Weekly chores

- **Status:** Draft
- **Issue:** [#8](https://github.com/adamchapp/Chores/issues/8)
- **Depends on:** S01

## Story

As a kid, I also see my weekly chores and can tick them off once a week, so
bigger jobs count towards my pet too.

## Acceptance criteria

1. **Given** the config has weekly chores, **then** they're shown separately from today's chores.
2. **When** I tick a weekly chore, **then** it stays done for the rest of the week and adds progress.
3. **Given** a new week starts (open question 1), **then** weekly chores show as not done again.
4. Ticking a weekly chore only counts once per week (as AC3 in S01).

## Not in this slice

- Chores on specific weekdays, rotation between kids, chores with deadlines

## Open questions

1. When does the week reset: Monday 00:00 or Sunday 00:00?
2. Is a weekly chore worth more than a daily one? Does it count towards the daily cap from S01?
