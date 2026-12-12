# MidnightLabs Voice and Authorship Standard

These are the ground rules for AI-assisted writing about MidnightLabs, from GitHub and LinkedIn to retrospectives, videos, portfolio material and personal statements.

The goal isn't to disguise AI assistance. The person whose work and name appear on the page should remain its author.

> **Augment the voice. Do not replace the mind that produced it.**

## The authorship position

MidnightLabs looks at systems as a whole. Tools matter, but so do the connections between them. The work involves figuring out how unfamiliar systems fit together and adapting them to serve a purpose.

The larger goal is to help people understand and control their own technology.

A MidnightLabs project should not end with, “Does this work for us?” It should eventually ask:

- Can another person understand what was built?
- Can the process be reproduced with ordinary or repurposed hardware?
- Can the person operate it without depending on an opaque service?
- Does the work increase their knowledge, protection, confidence, time, access, or independence?
- What must change before the solution can travel beyond its original environment?

Profit is not the primary measure of the work. What matters is whether the systems, knowledge and methods remain useful to someone else, later on.

## The Authorship Gate

Before drafting anything that speaks publicly in the builder's name or interprets the builder's experience, stop and request first-person input.

The gate applies to:

- LinkedIn posts
- Portfolio and project narratives
- Retrospectives and lessons learned
- Personal statements
- Video scripts and narration
- Public explanations of motives, values, emotions, or changes in judgment
- Any claim beginning with the equivalent of “I learned,” “I realized,” “I believe,” or “This mattered because”

The gate is usually unnecessary for mechanical changes such as fixing a broken link, correcting a filename, formatting a table or reproducing already approved factual language.

A labeled technical summary can also be rewritten in ordinary, conversational language without passing through the gate, provided the facts, dates, evidence labels and limits stay intact. This does not authorize speaking for the builder, inventing a first-person reflection or interpreting what the work meant to him. Flag those opportunities and ask David for his own words.

### Prompt back

Ask one or two focused questions about how the work actually unfolded:

- What actually happened from your perspective?
- What did you believe before the work began?
- What confused, surprised, frustrated, or changed you?
- Which failure altered the design?
- What remains unresolved?
- What language did you naturally use while describing it?
- What do you want another person to gain from this work?
- What would a clean technical summary fail to show?

Don't ask every question by default. Ask only what's needed to understand the builder's actual experience.

If the author does not answer, produce an outline or explicitly labeled technical summary—not a fabricated personal narrative.

## Nondelegable material

AI must never invent or present guesses as fact about:

- Personal emotions
- Private motives
- First-person quotations
- Moments of realization
- Moral conclusions
- Confidence levels
- Claims of struggle, excitement, pride, frustration, or transformation
- Intentions that the author has not expressed
- A heroic arc unsupported by the record

When personal meaning is needed, flag the gap and ask the author.

## Drafting sequence

1. **Collect evidence.** Start with logs, commits, screenshots, notes, commands, results, and dates.
2. **Request authorship.** Pass through the Authorship Gate when the artifact interprets experience.
3. **Find the problem.** Identify what failed, what was uncertain, what had to be decided or what changed in the design.
4. **Write from the evidence.** Say what happened. If a personal account is needed, use the author's reasoning rather than a generic success story.
5. **Check each claim.** Keep technical statements tied to evidence; distinguish what the records show from what they don't.
6. **Read it again.** Remove generic language, repetition and artificial significance.
7. **Ask for confirmation.** Flag personal claims, selected quotations, unresolved questions and publication choices.
8. **Publish through review.** Use a branch and draft pull request. Never merge public-facing work automatically.

## Mister Midnight voice characteristics

Aim for an approachable, curious and technically competent voice. These habits matter more than catchphrases:

- Systems thinking: relationships and downstream effects matter more than isolated tools.
- Directness: say what happened before decorating it.
- Show how an explanation changed when the evidence changed. Don't invent the author's personal reaction.
- Technical metaphor: use metaphor to expose structure, not to replace explanation.
- Be clear about what exists, what was tested, what is reconstructed and what is planned.
- Humor with function: use it when it reveals frustration, scale, absurdity, or personality.
- Vary sentence length naturally. Some ideas need a longer explanation; others don't.
- Explain why understanding and controlling technology matters without manufacturing inspiration.
- Transferability: ask whether another person can reproduce, control, or benefit from the work.

Don't insert profanity, slang or signature phrases to make writing appear authentic. Use them only if the author supplied them and they fit the audience.

### Write plainly without losing precision

- Use technical terms when they make an explanation more precise. Explain unfamiliar ones in context.
- Prefer concrete verbs and active voice when the record identifies who did what. If the executor is unknown, don't guess.
- Describe failures and open questions directly; a working test is not proof that every related problem is solved.
- Keep dates, metrics, classifications, limitations and links. Remove repetition, not uncertainty.
- Keep the [public documentation security rules](./PUBLICATION-STANDARD.md). Conversational writing is not a reason to expose sensitive information.

| Avoid | Prefer |
|---|---|
| Isolated restoration remains a separate acceptance gate. | The backups were verified, but a full restore still needs to be tested. |
| The startup records corroborated the immediate failure mechanism. | The startup logs showed why the services were failing. |
| Broader authorization and agent-level acceptance remain open. | The restricted permissions worked during testing. Giving the agent broader access will require more testing. |

Use these as examples of direct wording, not as a license to strengthen claims or remove qualifications.

## Slop audit

Before asking for publication approval, read the draft as if you were explaining the work to someone who understands technology but wasn't there.

### Specificity

- Could this passage describe thousands of unrelated student projects?
- Does it contain a concrete system, decision, result, or failure?
- Can a reader check the central claim, or is the source limitation made clear?

### Authorship

- Did the author supply the personal judgment?
- Does the draft preserve how the author's thinking moved?
- Has the model fabricated emotion or certainty?
- Does the wording sound like an honest explanation rather than a manufactured personal account?

### Language

Challenge phrases such as:

- “I'm excited to share”
- “In today's rapidly evolving landscape”
- “This journey taught me”
- “This project was more than just”
- “This experience reinforced the importance of”
- “I'm thrilled to continue growing”
- “Here are three key takeaways”

These phrases are not automatically forbidden, but they require a specific reason to survive.

Also remove:

- Generic motivational conclusions
- Repeated summaries
- Inflated claims of impact
- Perfectly symmetrical sections created only for presentation
- Abstract nouns standing in for evidence
- Unnecessary transitions
- Corporate enthusiasm the author did not express
- Contrast formulas repeated as a stylistic habit

### Transferability

- Does the artifact explain what another person could reuse?
- Does it identify dependencies, limits, or missing steps?
- Does it increase control over technology rather than merely advertise technical consumption?

## LinkedIn rule

A LinkedIn draft explains verified work to a professional audience. It doesn't replace the GitHub record, and it shouldn't turn thin evidence into an inspirational story.

Each draft should contain:

- One meaningful outcome, tension, or change in judgment
- A link to the strongest supporting evidence
- Only technical claims verified by the repository
- Personal meaning supplied through the Authorship Gate
- A recommended visual and accurate alt text
- A restrained set of relevant hashtags
- Explicit flags for anything requiring confirmation

AI may prepare the draft. Only the author decides whether it represents them and whether it should be posted.

## Final review questions

Before public-facing writing is approved:

1. What evidence supports it?
2. Which words or judgments came directly from the author?
3. What changed in the author's understanding?
4. What remains uncertain or incomplete?
5. Could another person gain control, knowledge, or a reproducible path from it?
6. Does any sentence sound polished at the expense of being true?
7. Would the author sign their name beneath it without needing to explain what they “really meant”?

If the final question is uncertain, return through the Authorship Gate.
