# Pattern 01: The mind does not experience information neutrally

## Principle

Human working memory is strictly limited. How information is presented changes how much of it a person can process, remember and act on, independent of the information's content. This is not a matter of intelligence or effort. It is a structural feature of the mind.

## Evidence base

- Sweller, J. (1988). Cognitive Load During Problem Solving: Effects on Learning. *Cognitive Science*, 12(2), 257–285. Sweller's original paper proposed cognitive load theory, which distinguishes three kinds of load: intrinsic (the difficulty of the material itself), germane (the effort of building lasting understanding), and extraneous (the load created by how information is presented, which designers can control).
- Reeves, B., & Nass, C. (1996). *The Media Equation: How People Treat Computers, Television, and New Media Like Real People and Places.* Cambridge University Press. Reeves and Nass showed that people respond to media and interactive systems with the same cognitive and emotional patterns they use for real people and spaces, which means interface choices carry social and attentional weight beyond their informational content.
- Microsoft Research's work on interruption (Horvitz et al.) has demonstrated that notifications, pop-ups and context switches carry measurable costs to attention and task performance.

## Design implication

AI systems that present information to humans (assistants, decision-support tools, chat interfaces, agent interfaces) should minimize extraneous load. This means limiting interruption, grouping related information, surfacing one decision at a time where possible, and letting the user set the pace of exchange.

## Design practice

- Batch non-urgent updates into predictable intervals by default, and keep time-sensitive, safety-related or user-requested notifications immediate.
- When an AI assistant returns a response, structure it so the most important information is legible in the first screen without scrolling or expanding.
- Avoid stacking modal dialogs, confirmation prompts and system messages on top of each other.
- When the system must interrupt, name the cost: tell the user what task they were on and let them return to it in one click.

## Failure modes

- **Paternalistic over-protection.** Treating every notification as extraneous and hiding information the user needs, which creates a different kind of load (uncertainty and search cost).
- **Hidden state.** Reducing surface complexity by hiding what the system is doing, which leaves the user guessing and holding that uncertainty in their head.
- **One-size-fits-all pacing.** Assuming every user needs the same density of information, when cognitive capacity varies with fatigue, context and condition.

---

*License: CC BY 4.0. Cite as* Pattern Commons: The mind does not experience information neutrally. (https://github.com/nabilasaci/pattern-commons/edit/main/patterns/01-information-is-not-experienced-neutrally.md)
