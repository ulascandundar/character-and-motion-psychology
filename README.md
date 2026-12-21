# character-and-motion-psychology

An [Agent Skill](https://agentskills.io) that helps AI agents (Claude Code, OpenAI Codex, GitHub Copilot, Cursor, Gemini CLI, OpenCode and others) design and critique **aliveness in interfaces**: mascots, assistant avatars, voice orbs, animated icons, and the emotional moments of a product (waiting, success, error, empty states, first launch, haptics, sound).

It exists to stop "AI slop" motion design: happy eyes, waving hands, confetti on every tap, idle loops that never end. Instead it grounds every proposal in what perception science, developmental and social psychology, human-robot interaction research, and animation practice say actually makes something feel alive.

## The core idea

**Behavior beats appearance.** People see life in motion that starts by itself, aims at a goal, and answers what *they* just did. Static cuteness fades, identical reactions habituate, and every humanlike cue raises expectations that get punished when broken. So the skill makes the agent ask, for every idea: *What triggers it? What does it tell the user? Does the element want something?*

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
.claude-plugin/                  Claude Code plugin and marketplace manifests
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
evals/                           test prompts and assertions (Claude Code eval format; the prompts are plain Markdown you can run in any agent)
```

Every finding in the references carries an evidence label: **Strong**, **Moderate**, **Practitioner**, **Regulatory** or **Contested**. It also carries its source and a design translation with an anti-pattern.

## Install

The skill uses the open [Agent Skills](https://agentskills.io) format: a folder with a `SKILL.md` file and a `references/` folder. Any agent that supports the format can load it. Keep the folder name `character-and-motion-psychology`, because the format requires it to match the skill's `name`.

**Claude Code, as a plugin**: the repository is also a plugin marketplace, so Claude Code can install it and keep it updated. Run this inside Claude Code (version 2.1.275 or later):

```
/plugin install character-and-motion-psychology --marketplace ulascandundar/character-and-motion-psychology
```

On older versions, add the marketplace first with `/plugin marketplace add ulascandundar/character-and-motion-psychology`, then run `/plugin install character-and-motion-psychology@ulascandundar`.

**Quickest, for most agents**: the [skills CLI](https://github.com/vercel-labs/skills) asks which agents to install for (`-g` installs for your user instead of the current project):

```bash
npx skills add ulascandundar/character-and-motion-psychology
```

**Or clone it into the folder your agent reads:**

| Agent | For you (all projects) | For one project (shared with the team) |
|---|---|---|
| Claude Code | `~/.claude/skills/` | `.claude/skills/` |
| OpenAI Codex | `~/.agents/skills/` | `.agents/skills/` |
| GitHub Copilot (CLI, VS Code, cloud agent) | `~/.copilot/skills/` | `.github/skills/` |
| Cursor | also reads `~/.claude/skills/` and `~/.codex/skills/` | `.cursor/skills/` |
| Gemini CLI | `~/.gemini/skills/` or `~/.agents/skills/` | `.gemini/skills/` or `.agents/skills/` |
| OpenCode | `~/.config/opencode/skills/`, also `~/.claude/skills/` and `~/.agents/skills/` | `.opencode/skills/` |

For example, one clone into `~/.agents/skills/` serves Codex, Gemini CLI and OpenCode:

```bash
git clone https://github.com/ulascandundar/character-and-motion-psychology ~/.agents/skills/character-and-motion-psychology
```

These paths were checked against each tool's documentation in December 2026 and change between releases; if the skill does not show up, check your tool's docs. Some tools ask you to enable skills in their settings first (Gemini CLI, for example).

**Claude apps** (claude.ai, desktop, mobile): download the repository as a zip and upload it where you or your organization manage skills.

**Agents without skill support**: point the agent at the skill from its instruction file (`AGENTS.md`, a rules file, or a system prompt):

```markdown
When designing, animating or critiquing a mascot, assistant avatar, voice orb,
animated icon, or an emotional moment (loading, success, error, empty state,
first launch, haptics, sound), first read
path/to/character-and-motion-psychology/SKILL.md and follow it. Read files in
its references/ folder only when SKILL.md points to them.
```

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

The reference files summarize published research in their own words and link to the original papers. Findings, author names, and titles are cited for attribution; all rights in the cited works remain with their authors and publishers. Product and company names (for example Duolingo, Microsoft Office Assistant, WALL-E, Cozmo, ChatGPT, Siri, Alexa, Rive, Lottie, and the other tools and products named in this repository) are trademarks of their respective owners and are used only to identify the products discussed. This project is not affiliated with, endorsed by, or sponsored by any of them.

## Contributing

Corrections to citations, new findings with sources, and new eval cases are welcome. Keep the evidence labels honest and paraphrase sources rather than quoting them.

## License

The license applies to this project's own text and files only, not to the works it cites. See [LICENSE](LICENSE).
