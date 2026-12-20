---
name: character-and-motion-psychology
description: Psychology-grounded design of aliveness and character in interfaces. Use whenever designing, animating, or critiquing a mascot, assistant avatar, robot, voice orb, animated icon, or any element meant to feel alive, and for the emotional moments of an interface (loading and waiting, success, error, empty states, first launch, haptic and sound feedback). Trigger on requests like "make it feel alive", "give it personality", "make it cute", "add delight", "more playful", "not AI slop", "more creative", "use human psychology", "users should bond with it", or when an expression or animation idea was rejected as meaningless, in any language. Consult it before adding facial expressions, eyes, limbs, sparkles, confetti, or new illustrations. Not for pure layout, color, or typography questions.
license: MIT
---

# Character and motion psychology

This skill turns "make it feel alive" into design decisions that have a reason. It is built on perception science, developmental and social psychology, human-robot interaction research, and animation practice. Use it to design new behavior (Design mode) or to critique existing motion and characters (Audit mode).

## The core idea: behavior beats appearance

Four findings carry most of the weight. Keep them in mind for every decision:

1. **Life is read from motion, not from faces.** People see intention in plain shapes that start by themselves, change speed or direction, aim at a goal, or react to something else (Heider & Simmel; Tremoulet & Feldman). A path that tells a story beats any facial detail.
2. **Contingency makes something someone.** Infants follow the "gaze" of a faceless blob that responded to them, and ignore a face that did not (Johnson et al. 1998). A toy car that answered babies on time built stronger expectations than a human stranger did (Cornell, 2024). What bonds is a timely, tailored response to what the user just did.
3. **Static cuteness and identical reactions fade.** Big eyes and round faces raise liking (baby schema), but they do not create life. A robot in a toddler classroom lost the children when it switched to repeated dancing and won them back with interactive behavior (Tanaka et al. 2007). Delight habituates.
4. **Every humanlike cue raises expectations, and broken expectations are punished.** Faces in interfaces add little to performance (Yee et al. 2007); humanlike bots lower satisfaction for users who arrive angry (Crolic et al. 2022); Clippy's problems were timing and interruption, not its looks (Horvitz 1999; Swartz 2003).

So: **changing an expression is not a design.** "Make the eyes happy", "add a wave", "add hearts" fail because nothing in them answers what the user did. Find the behavior and the meaning first. Expression comes last, and is often unnecessary.

## Choose the mode

- **Design mode**: the user wants new behavior, a character concept, a state model, or ideas for a moment. Go to the Design workflow.
- **Audit mode**: the user shows existing motion, a mascot, a flow, or complains that something feels annoying, dead, cheesy, or "slop". Go to the Audit workflow.

If both apply (for example "this feels dead, what should it do instead?"), audit briefly, then design.

## Design workflow

### 1. Read the context

Establish, from the conversation and the codebase, before proposing anything:

- **What the element is** and its role. If the user said it is decorative, it stays decorative: do not give it a new function (opening screens, navigating) unless asked. Function makes a character unpredictable and changes the product.
- **Stakes**: money, health, legal, deadlines, or children raise the bar. Expressiveness should shrink as stakes and user frustration rise.
- **Audience and culture**: age, markets, and languages (see `references/culture.md`).
- **Platform and art style**: the existing drawing language (pixel, flat, 3D, line) is a constraint. New art in a different style reads as slop.
- **History**: look for previously rejected ideas in project notes, memory, or the conversation. Proposing a rejected idea again throws away the user's trust.

Ask only when a missing fact would change the answer (usually stakes or audience). Otherwise state your assumption and continue.

### 2. Answer the three meaning questions

For every candidate behavior, write down:

1. **What triggers it?** A user action (touch, drag, voice, scroll, return after absence) or a true system state (loading, done, failed, offline). A timer is not a trigger.
2. **What does it tell the user?** "I saw you", "I am working on X", "it worked", "it did not, here is what to do", "I'm here when you need me".
3. **Does it have a will?** Is the element only pushed around, or does it want something (to return home, to look at what changed, to stay near the user's finger)? Goal-directed behavior is the cheapest strong cue of life.

A behavior that answers none of these is decoration: drop it or tie it to a meaning.

### 3. Pick the lever

| Lever | What it does | Example in an interface | Read |
|---|---|---|---|
| Self-propelled, goal-directed motion | Reads as intention | Element leans, then heads for its dock on its own | core-aliveness §A |
| Contingent response | Builds attachment and agency | Reaction scaled to the speed of the user's drag | core-aliveness §B |
| Orientation and gaze | Signals attention, steers the user's eyes | Character turns to the field the user is typing in, then back | core-aliveness §C |
| Forethought and outcome reaction | Makes actions look intended | 150–400 ms glance at the target before acting; different reaction to success and failure | core-aliveness §G, motion-craft |
| Harmless clumsiness (pratfall) | Endears, once competence is established | Bumps the screen edge, wobbles, recovers. Never in the task itself | core-aliveness §F |
| Care invitation | Deeper bond than amusement | It tips over and can be set upright; it naps when idle | core-aliveness §B |
| Honest effort display (labor illusion) | Raises perceived value of waits | Named real steps while working; stops when data arrives | emotional-moments §A |
| Peak and end | Experiences are remembered by their worst/best and last moment | Spend craft on errors and the final step, not on every tap | emotional-moments §B |
| Rationed, varied delight | Slows habituation | Reaction families with no-repeat, rare variants, shorter on repeat | emotional-moments §D |
| Turn-taking timing | Feels attentive in conversation | Acknowledge the end of the user's turn within 200–300 ms | ai-assistant-presence §A |
| Distinct, truthful states | Makes an assistant legible and trustworthy | Separate "thinking" from "uncertain"; never fake progress | ai-assistant-presence, State model |
| Rhythm matching | Small affiliation boost (contested) | Hidden easter egg: matches the tempo of repeated taps | core-aliveness §D |

### 4. Shape the motion

Read `references/motion-craft.md` before writing motion. The short version: **forethought → action → reaction to the outcome → settle → visible waiting**. Use anticipation, squash and stretch within 5–15 %, follow-through, arcs, and timing as tools for legibility, not ornament. Choose one level of stylization and keep every channel at it (shape, eye rendering, motion fidelity, sound): mismatch is the main road into the uncanny valley.

### 5. Run the slop test

Rethink any idea that gets a "yes" here:

- Does it only change appearance (eye shape, color, glow) while behavior stays the same?
- Does it add a new limb, symbol, or prop (arms, legs, hearts, stars, exclamation marks, confetti) when the existing body could carry the meaning?
- Does it play identically every time? Will the third viewing annoy?
- Does it run on a timer instead of a trigger?
- Does it animate forever? Idle life should be sparse and should stop or sleep. An object that is still in real life (a coin, a card, a document) may simply stay still until touched.
- Does it block, delay, or interrupt the user's next action, or pull their eyes away while they work?
- Does it claim a feeling or a state that is not true (fake progress, staged "thinking" on instant work, sadness to pull users back)?
- Is it a generic cuteness cliché (happy ^ ^ eyes, heart eyes, bouncing emoji) rather than something specific to this product and moment?
- Does it break the existing art style or stylization level?

### 6. Check the guardrails

- **Ethics** (`references/ethics.md`, red-lines table): apply the *remove-the-character test* (a design heuristic of this skill): if taking the character out would change what the user decides, the character is doing persuasion and needs a hard look. The reason to care: in Luguri & Strahilevitz's experiments, mild dark patterns raised sign-ups substantially without provoking backlash, and a cute character makes manipulation feel mild. A character never shows sadness, hurt, or need when the user declines, leaves, or breaks a streak; it never pressures children; variable rewards stay cosmetic; an AI character discloses that it is AI. Two rules catch most problems: **react to presence, never to absence** (a gift or big welcome after days away still rewards absence and trains the user to notice the gap), and **stay neutral during choices** (the character does not look at, point at, or cheer for one option, and shows the same calm whatever the user picks). Rewards tied to spending or order count are treated here as a dark pattern, even when they look like celebration.
- **Culture** (`references/culture.md`): express emotion through more than one channel (eyes, mouth, body), because cultures read faces from different regions; make expression intensity a tunable setting; mirror travel direction in right-to-left languages, but not artwork or logos; have gestures and humor reviewed locally.
- **Accessibility** (`references/accessibility.md`, checklist): reduced motion replaces motion with fades or static poses and keeps the feedback; idle loops stop within 5 s or can be paused (WCAG 2.2.2); no flashing above 3 per second; no parallax, full-screen travel, or sustained sway; every state has a text label for screen readers; for autistic users, the same event gets the same response.
- **Performance** (`references/platform-notes.md`): idle life must not render every frame; pause offscreen and in the background; time animations from timestamps, not frame counts.

### 7. Present the directions

Offer **two or three directions**, written as behavior cards (template below). Describe each from the user's point of view ("When you drag it far away, it keeps glancing back at its empty dock"), give the evidence in one sentence, and be honest about scope (new art, files touched, function changes). Put side ideas, like hidden easter eggs, separately and keep them small. Write in the user's language. Cite sources as links, but do not turn the answer into a literature review: the user wants the behavior, not the bibliography.

## Keep the answer short

The research is here so the answer can be short and right, not so it can be long. A designer reads the first screen and decides. Budget:

- **Lead with the answer**: the recommendation and a one-row-per-direction summary table, within the first ~150 words.
- **Whole answer**: aim for roughly 900–1,500 words (about 6–10k characters). Go longer only when the user asks for a full spec.
- **Cards**: one line per field. If a field needs a paragraph, the idea is not clear yet.
- **State models**: at most about 8 core states. Fold rare situations into sub-states or list them in one line as optional.
- **Implementation notes, test plans, metrics**: a few bullets with the exact API names, or offer them as a follow-up instead of writing them out.
- **Sources**: link inline next to the claim; no separate bibliography unless asked.

Cut anything the user would skip: restated principles, long rationales for ideas you rejected, and generic advice that is not specific to this product.

## Cite carefully

Citing a study makes a claim sound settled, so a wrong citation does more harm than none.

- Cite only what the reference files say a source supports. Do not stretch a study past its setting: a finding on photographs of faces is not evidence about cartoon mascots, and a study on praise from computers does not show that praise must be contingent. When you extend a finding, say "likely" or "by analogy" and drop the citation.
- When a reference file marks a source as unverified, read only in summary, or Contested, either say so or leave it out.
- Never cite a paper, number, or DOI that is not in the reference files unless you have verified it yourself in this session.
- Practitioner claims (how a known product animates) are examples, not evidence.
- The **Design translation** bullets in the reference files, and the heuristics in this file (the slop test, the remove-the-character test, "react to presence, never to absence"), are this skill's recommendations, not the cited authors' findings. Attribute the finding to the paper and the rule to the design: "Fogg and Nass found that even random praise from a computer works on people; that is exactly why praise here is tied to real outcomes", not "praise must be contingent (Fogg & Nass)".
- Use evidence labels sparingly and in plain words ("well replicated", "one small study", "contested") where the strength of a claim changes the decision. Do not tag every sentence.

## Write for the reader

The reader has not seen this skill. Never mention its internal names: red-line numbers, checklist names, "slop test", reference file names, or "the skill". Say the reason in plain words instead. When a platform is named, name its exact reduced-motion and haptics APIs (see `references/platform-notes.md`) rather than saying "respect reduced motion".

## Behavior card template

```markdown
### <Name>: <one line, from the user's point of view>
- **Trigger:** <user action or true system state>
- **Beats:** forethought → action → reaction → settle (what moves, how far, which direction)
- **Tells the user:** <the message>
- **Why it works:** <finding> (<evidence: Strong / Moderate / Practitioner / Contested>)
- **Timing:** <ms values per beat>
- **Second and hundredth time:** <variation, shortening, rarity>
- **Reduced motion and accessibility:** <static or fade alternative, screen-reader text>
- **Guardrails:** <stakes, ethics, culture notes>
- **Cost:** <new art or not, files or components, runtime cost and how idle stays cheap>
```

## Audit workflow

1. **Inventory** every animated element and emotional moment in scope: idle, touch, drag, loading, success, error, empty, first launch, return, sound, haptics.
2. **For each one**, answer the three meaning questions and run the slop test and guardrails.
3. **Report** in this structure:

```markdown
## Summary
<2–3 sentences: what works, the root problem>

## Findings
| # | Moment | Problem | Principle it breaks | Severity | Fix |
|---|---|---|---|---|---|
Severity: Blocker (blocks or misleads the user, breaks accessibility or ethics) · Major (annoys, habituates, or wastes the moment) · Minor (polish)

## Top three changes
<ordered, each one a behavior card or a precise edit>
```

Keep the findings table to the 6–8 issues that matter; put things to delete in the table with the fix "remove". The same length budget applies.

Common audit findings: the same celebration every time (habituation), celebration that blocks input, spinners that hide what is happening, cheerful characters during serious errors, idle loops that never stop, reactions on timers, faces that look at nothing, and reduced motion that deletes feedback instead of replacing it.

## Timing cheat sheet

| Moment | Target | Source |
|---|---|---|
| Acknowledge a touch | within ~100 ms (press state, haptic, a glance) | Card, Moran & Newell; Nielsen |
| Acknowledge the end of a spoken turn | 200–300 ms, even if the answer takes longer | Stivers et al. 2009 |
| Silence that reads as reluctance | ≥ ~700 ms in conversation | Kendrick & Torreira 2015 |
| Forethought before an action | 150–400 ms | Takayama et al. 2011 (practice) |
| Show "busy" | only if work exceeds ~1 s | Nielsen |
| Show progress, estimate, and cancel | when work exceeds ~10 s | Nielsen |
| Small entrance / medium transition | ~150 ms / 200–300 ms | Design systems (Material, Atlassian) |
| Success settle | ≲ 400–600 ms, input never blocked | emotional-moments, ai-assistant-presence |
| Haptic tick | 10–20 ms, on the contact frame | Android haptics principles |
| Idle micro-action | every 4–12 s at random, after the user stops interacting | practice |

Animations must never take longer than the work they represent, and celebration must never delay the next action past ~1 s.

## Reference files

Read only what the task needs:

- `references/core-aliveness.md`: animacy, contingency, gaze, rhythm, cuteness, uncanny valley, CASA, anthropomorphism, pratfall, animation craft for robots, novelty decay. Read for any character work.
- `references/emotional-moments.md`: waiting, progress, response-time limits, peak-end, errors, first impressions, rewards and habituation, micro-interactions, haptics, sound, empty states.
- `references/ai-assistant-presence.md`: turn-taking, silence, streaming, labor illusion for AI, embodiment and trust, uncertainty and breakdowns, Clippy, a 13-state presence model.
- `references/motion-craft.md`: animation principles applied to interfaces, idle behavior design, variation systems, the forethought-to-settle beat structure.
- `references/case-studies.md`: Cozmo, Keepon, QRIO, WALL-E, Duolingo, Clippy, and what each teaches.
- `references/ethics.md`, `references/culture.md`, `references/accessibility.md`: guardrails with red lines and checklists.
- `references/platform-notes.md`: reduced-motion APIs, animation runtimes (Rive, Lottie, Skia, three.js, SwiftUI, Compose), performance and battery, haptics, sound, gestures, idle state machines, testing. Read before writing code.

Evidence labels used throughout: **Strong** (replicated, peer-reviewed), **Moderate** (one or a few studies), **Practitioner** (design systems, industry practice), **Regulatory** (law or standard), **Contested** (conflicting results). Say which one you are leaning on when it matters.
