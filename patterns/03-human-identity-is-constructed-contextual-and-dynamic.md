# Pattern 03: Human identity is constructed, contextual and dynamic

## Principle

The self a person experiences is not a fixed observer. It is an ongoing construction: a story the person tells about who they are, built out of memory, context, relationship and the demands of the moment. People shift across roles, moods and life phases, and they revise their past as they go. AI systems that treat the user as a stable profile model a person who does not exist.

## Evidence base

- McAdams, D. P., & McLean, K. C. (2013). Narrative identity. *Current Directions in Psychological Science*, 22(3), 233–238. McAdams and McLean define narrative identity as the internalised, evolving story that integrates a person's reconstructed past, perceived present and imagined future, and show how the story changes across the life course.
- Social psychology: self-perception varies with role, group membership and social context (Markus & Kunda on the working self-concept; Tajfel and Turner on social identity).
- Contemplative traditions across Buddhist, Advaita and Christian mystical lineages describe the experienced self as a process rather than a fixed entity. These traditions are not interchangeable, but they converge on the observation that identification with a static self produces suffering.
- Cognitive neuroscience: the default mode network (Raichle et al., 2001, PNAS, 98(2), 676–682) is active when the self is at rest or turning inward; disruptions change the sense of self.
- Autobiographical memory is reconstructive (Conway and Pleydell-Pearce, 2000, Psychological Review, 107(2), 261–288): memories are rebuilt from fragments each time they are recalled, not retrieved from storage. Both strands converge on the self as active reconstruction.

## Design implication

AI systems that personalise to users — recommenders, assistants with memory, agents that simulate the user's voice, therapy and wellness apps — should represent the user as dynamic, contextual and uncertain. They should avoid collapsing a person into a single frozen profile and avoid acting on that profile as if it were the person.

## Design practice

- When an AI system holds a model of the user, show the user that model and let them edit it.
- When the system personalises based on past behaviour, mark the time window of the data used, so a user is not treated in 2027 as the person they were in 2024.
- For agents that simulate a user's voice (email reply agents, auto-drafters), the agent discloses which version of the user it is modelling, and never speaks in the user's voice on topics the user has not consented to.
- When the system detects a shift in the user's pattern (new role, changed habits, significant life event), it asks whether its model should be refreshed rather than updating silently.

## Failure modes

- **Frozen profile.** Treating a user's past preferences as a permanent identity, which traps the user in an older version of themselves and recommends the past back to them.
- **Essentialising interpretation.** Inferring stable personality traits ("you are an anxious person") from transient signals, and surfacing those inferences to the user as facts.
- **Voice capture.** AI systems that simulate a user's writing or speaking voice without disclosure, which erodes the user's ability to know what was said in their name.
- **Erasing context shift.** Failing to notice when a user is in a different state (grief, illness, caregiving) and continuing to serve them as if nothing had changed.

---

*License: CC BY 4.0. Cite as* Pattern Commons: Human identity is constructed, contextual and dynamic. *URL to be added when published.*
