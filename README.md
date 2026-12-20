# character-and-motion-psychology

An [Agent Skill](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) that helps Claude design and critique **aliveness in interfaces**: mascots, assistant avatars, voice orbs, animated icons, and the emotional moments of a product (waiting, success, error, empty states, first launch, haptics, sound).

It exists to stop "AI slop" motion design: happy eyes, waving hands, confetti on every tap, idle loops that never end. Instead it grounds every proposal in what perception science, developmental and social psychology, human-robot interaction research, and animation practice say actually makes something feel alive.

## The core idea

**Behavior beats appearance.** People see life in motion that starts by itself, aims at a goal, and answers what *they* just did. Static cuteness fades, identical reactions habituate, and every humanlike cue raises expectations that get punished when broken. So the skill makes Claude ask, for every idea: *What triggers it? What does it tell the user? Does the element want something?*

## What it does

- **Design mode**: proposes two or three behavior-driven directions as compact *behavior cards* (trigger, beats, message, evidence, timing, repetition, reduced motion, guardrails, cost).
- **Audit mode**: reviews existing motion or a mascot and returns a severity-ranked findings table with concrete fixes.
- **Guardrails** built in:
  - **Ethics:** no guilt-tripping mascots or confirmshaming, no steering purchase choices, and no manipulation of children; AI characters disclose that they are AI.
  - **Culture:** expression uses more than one channel, travel direction mirrors in right-to-left languages, and gestures and humor get local review.
  - **Accessibility:** reduced motion replaces motion instead of deleting it, WCAG 2.2.2 and 2.3.3 are covered, and there are notes for vestibular, autistic and older users.
- **Platform notes** for web, iOS (UIKit and SwiftUI), Android (Views and Compose), React Native (Reanimated and Skia), Flutter, Rive, Lottie and three.js. They cover reduced-motion APIs, render-on-demand idle loops, haptics, sound, gestures and testing.

## What's inside

```
SKILL.md                         workflow, levers, slop test, guardrails, templates, timing cheat sheet
references/
  core-aliveness.md              animacy, contingency, gaze, rhythm, cuteness, uncanny valley, CASA, pratfall
  emotional-moments.md           waiting, progress, response-time limits, peak-end, errors, rewards, haptics, sound
  ai-assistant-presence.md       turn-taking, silence, streaming, embodiment and trust, uncertainty, a state model
  motion-craft.md                animation principles for interfaces, idle design, variation systems
  case-studies.md                Cozmo, Keepon, QRIO, WALL-E, Duolingo, Clippy, companion bots
  ethics.md                      dark patterns, streaks, children, companion AI, EU AI Act, red lines
  culture.md                     faces, display rules, kawaii, color, RTL, gestures
  accessibility.md               WCAG, vestibular, photosensitivity, autism, ADHD, screen readers, older adults
  platform-notes.md              APIs and pitfalls per platform
evals/                           test prompts and assertions (claude plugin eval format)
```

Every finding in the references carries an evidence label: **Strong**, **Moderate**, **Practitioner**, **Regulatory** or **Contested**. It also carries its source and a design translation with an anti-pattern.

## Install

**Claude Code** (personal skill):

```bash
git clone https://github.com/<you>/character-and-motion-psychology ~/.claude/skills/character-and-motion-psychology
```

Or put it in a project's `.claude/skills/` folder so the whole team gets it.

**Claude apps**: download the repository as a zip and upload it where your organization manages skills.

## Use

Just ask naturally; the skill triggers on requests like:

- "Our mascot feels dead, make it feel alive (React Native + Skia)"
- "Audit our order-confirmation animation, users say it's annoying"
- "Design the states for our voice assistant orb"
- "This idea feels like AI slop, give me something better"

It works in any language; it answers in the user's language.

## Evidence and limits

The research was compiled in December 2026 from peer-reviewed papers, standards, regulations and platform documentation. Many findings come from infants or physical robots and are applied to screen interfaces by analogy; the reference files say so where it matters. Each file lists its contested points and gaps. Treat the skill as a well-sourced starting point, not as a substitute for testing with your users.

Notes on the ethics and regulatory content: it summarizes published research and public regulatory documents for design purposes. It is not legal advice; have a lawyer review compliance questions for your product and market.

## Sources and trademarks

The reference files summarize published research in their own words and link to the original papers. Findings, author names, and titles are cited for attribution; all rights in the cited works remain with their authors and publishers. Product and company names (for example Duolingo, Microsoft Office Assistant, WALL-E, Cozmo, ChatGPT, Siri, Alexa, Rive, Lottie, and other names mentioned in the reference files) are trademarks of their respective owners and are used only to identify the products discussed. This project is not affiliated with, endorsed by, or sponsored by any of them.

## Contributing

Corrections to citations, new findings with sources, and new eval cases are welcome. Keep the evidence labels honest and paraphrase sources rather than quoting them.

## License

The license applies to this project's own text and files only, not to the works it cites. See [LICENSE](LICENSE).
