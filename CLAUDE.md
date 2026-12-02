# Notes for Claude

## How we work

- Work is delivered in small vertical slices. Specs live in `docs/backlog/`,
  one file per slice, each with a matching GitHub issue.
- One slice = one branch = one PR. Build only what the slice's acceptance
  criteria ask for; anything in its "Not in this slice" list stays out.
- **Ask before adding any dependency, service, framework or architectural
  pattern.** Don't decide technical questions silently. Raise them as a
  question and record the answer in `docs/backlog/decisions.md`.
- Before writing code, give a short plan that lists your assumptions, and wait
  for approval.
- `docs/PLAN.md` is a long-term vision, not a build plan. Where it and the
  backlog disagree, the backlog wins.

## Product guardrails

- Kids' data is minimal by design (UK Children's Code): no contact details,
  real names, location or third-party trackers for kids.
- No guilt or pressure mechanics: the pet may look sleepy but never loses
  progress, and there are no countdowns or streak-loss warnings.
