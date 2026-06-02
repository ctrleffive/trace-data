---
title: "Trust and health checks"
tier: derived
generated_by: {agent: claude-code, model: opus-4-8, date: 2026-05-31}
derived_from: [trace-user-guide]
last_verified: 2026-05-31
---

# Trust and health checks

The safeguard that lets you rely on a Trace wiki is that its rules are enforced by a program, not by
goodwill. An impartial checker re-confirms that every rule held — and it does so regardless of which
assistant produced the work.[@trace-user-guide ¶12 "an automatic checker verifies the rules were followed no matter which AI did the work"]
Because the guarantee is mechanical, it survives switching models or even switching vendors: the
verification doesn't care who wrote the page, only whether the page obeys the contract. In practice
you invoke it with one sentence and read off a single verdict, no expertise required.[@trace-user-guide ¶12 "you get a plain healthy-or-not verdict"]

## When a source turns out to be wrong

Trust also has to survive bad news. When a source you once relied on is discredited, marking it as
retracted sets off an automatic sweep: the system finds every claim that leaned on it and flags them,
so an error can never quietly persist in the background.[@trace-user-guide ¶12 "every claim that depended on it is flagged automatically so nothing silently stays wrong"]
This is the deeper point about why the library is dependable — its integrity rests on an impartial
audit, not on the hope that the assistant happened to behave.

See also [[reading-your-wiki]] and back to [[getting-started-with-trace]].
