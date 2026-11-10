# Naming

Once you have more than two or three agents, names matter. A good name tells you who it is and what it does without opening it.

## The general form

- **Squad:** one project, such as "Lemonade Game".
- **Lane:** one feature inside the project, such as "Weather". Each lane has one [Buddy](Concepts-Buddy), one [Lead](Concepts-Lead) and its [workers](Concepts-Worker).
- **Code:** a short tag of 2 to 5 letters for each lane, such as `Bug` or `ADE`.
- **Buddy:** `<Code> Buddy`, or `<Code> Buddy · <topic>`
- **Lead:** `★ <Code><ord> · <objective>`, such as `★ Bug1 · fix login`. The next Lead after a [handoff](Concepts-Handoff) is `Bug2`.
- **Retired Lead:** `(old) <Code><ord> · <objective>`
- **Worker:** `<Code><ord> · <job>`

Rules:

- Put the lane code first, so a sorted list groups by feature.
- Do not put the model name in the title. It changes, and the tool already shows it.
- Only one live Lead and one live main Buddy per lane. A project can run many lanes at once.
- Rename a retired agent to `(old)` so you never talk to the wrong one.

**VibeSquad:** it sets titles from labels (squad, lane, role) and flags titles that do not match. Its naming standard is [NAMING.md](https://github.com/Pizzarar/VibeSquad/blob/HEAD/docs/NAMING.md).

In any other agent, rename each chat by hand. Use the same pattern.

> **Aub:** I kept replying in lanes I shouldn't have been in, like talking straight to a DeepSeek auditor or an art lead. Naming helped, but what actually fixed it was VibeSquad.

---
_Mirrored from [guide/](https://github.com/Pizzarar/VibeSquad/tree/v0.2.9/guide) at v0.2.9; edit there, not here._
