# Ethics and dark patterns

## Contents

  - A1. Dark patterns are common, catalogued, and increasingly shared vocabulary between researchers and regulators
  - A2. Mild manipulation is the dangerous kind: it works and does not trigger backlash
  - A3. Confirmshaming and guilt-tripping characters
  - A4. Streaks: intact streaks motivate, but highlighting a broken streak backfires
  - A5. Variable rewards and compulsive loops
  - A6. People respond to praise from a computer even when they know it is meaningless
  - A7. Children treat characters as social and moral others, and can be socially pressured by them
  - A8. Companion characters: emotional manipulation at exit and emotional dependency
  - A9. EU law now reaches AI characters directly (AI Act Art. 5 and Art. 50; DSA Art. 25)
  - A10. Consumer-protection and children's codes (UK ICO, US FTC)
  - Red lines (never ship) and safe alternatives
- **Gaps / contested points**


Scope: where aliveness and character turn into manipulation, and the red lines that follow.

Evidence labels: **Strong** (replicated / meta-analytic / large-sample peer-reviewed), **Moderate** (single peer-reviewed study or small samples), **Practitioner** (platform guidelines, industry data, journalism), **Regulatory** (law, regulator guidance, enforcement), **Contested** (credible disagreement in the literature). Sources were checked for existence in December 2026; where only an abstract or secondary summary was reachable, the finding says so. All text is paraphrased.

---

### A1. Dark patterns are common, catalogued, and increasingly shared vocabulary between researchers and regulators
- **Finding:** Gray et al. (CHI 2018) grouped practitioner-collected dark patterns into five strategies: nagging, obstruction, sneaking, interface interference and forced action. A crawl of ~53K product pages on ~11K shopping sites found 1,818 dark-pattern instances (15 types, 7 categories) on 1,254 sites (~11.1%), plus 22 third-party vendors selling them as turnkey features. A 2024 CHI ontology merged ten academic and regulatory taxonomies into 64 defined types across three levels.
- **Evidence:** Strong — large-scale crawl plus peer-reviewed taxonomies that regulators now cite.
- **Design translation:**
  - Audit every character behaviour against the five Gray strategies; a mascot that repeats a request after refusal is "nagging" no matter how cute it looks.
  - A character must never be the delivery vehicle for an interface-interference trick (e.g., the mascot visually pointing at the paid option while the free one is greyed).
  - Log the *purpose* of each character reaction (feedback, status, celebration); "increase conversion" alone is not a valid purpose.
  - **Anti-pattern:** a robot that bounces and waves beside the "Upgrade" button only, never beside "No thanks".
- **Sources:**
  - Gray, C. M., Kou, Y., Battles, B., Hoggatt, J., & Toombs, A. L. (2018). The Dark (Patterns) Side of UX Design. *CHI '18*. https://doi.org/10.1145/3173574.3174108 (open copy: https://par.nsf.gov/servlets/purl/10057203)
  - Mathur, A., Acar, G., Friedman, M. J., Lucherini, E., Mayer, J., Chetty, M., & Narayanan, A. (2019). Dark Patterns at Scale: Findings from a Crawl of 11K Shopping Websites. *Proc. ACM HCI 3 (CSCW)*, Art. 81. https://doi.org/10.1145/3359183 (preprint: https://arxiv.org/abs/1907.07032)
  - Gray, C. M., Santos, C., Bielova, N., & Mildner, T. (2024). An Ontology of Dark Patterns Knowledge. *CHI '24*. https://doi.org/10.1145/3613904.3642436

### A2. Mild manipulation is the dangerous kind: it works and does not trigger backlash
- **Finding:** In large online experiments, Luguri & Strahilevitz found that "mild" dark patterns roughly doubled sign-ups for a dubious service and "aggressive" ones came close to quadrupling them. Aggressive patterns produced a strong consumer backlash; mild ones did not. Less-educated participants were significantly more susceptible to mild patterns.
- **Evidence:** Strong — large, pre-registered-style experiments in a peer-reviewed law journal; widely cited by regulators.
- **Design translation:**
  - Cute characters naturally make manipulation feel "mild"; treat charm as an amplifier that needs *more* scrutiny, not less.
  - Run a "remove the character" test: if the decision would change once the mascot's emotion is removed, the emotion is doing persuasive work, so justify it or cut it.
  - Default to neutral framing on any choice that costs money, data or time.
  - **Anti-pattern:** a soft, sad-eyed character next to an opt-out that is technically neutral in wording.
- **Sources:**
  - Luguri, J., & Strahilevitz, L. J. (2021). Shining a Light on Dark Patterns. *Journal of Legal Analysis*, 13(1), 43–109. https://doi.org/10.1093/jla/laaa006

### A3. Confirmshaming and guilt-tripping characters
- **Finding:** Brignull's deceptive.design catalogue defines confirmshaming as using guilt or shame to steer a decision, typically via the wording of the decline option. Luguri & Strahilevitz found a confirmshaming variant raised opt-ins (roughly 20% vs. under 15% in control in one condition, per secondary reporting). Guilt-toned mascot reminders are widely discussed in the design press, but no peer-reviewed study has measured whether guilt delivered by a mascot changes behavior.
- **Evidence:** Moderate for confirmshaming efficacy; mascot-specific effects are untested.
- **Design translation:**
  - A character may react to *what happened* ("lesson saved"), never to *the user's worth or loyalty* ("you abandoned me").
  - The decline path gets the same neutral character state as the accept path; no sad face, slumped pose or tears on "No".
  - Humor that teases the user is opt-in (a "spicy" tone setting), never the default, and never in reminders tied to money, health or children.
  - **Anti-pattern:** a mascot that weeps, wilts or "dies" when the user skips a day or declines an offer.
- **Sources:**
  - Brignull, H. Confirmshaming. *Deceptive Patterns* (deceptive.design). https://deceptive.design/types/confirmshaming/

### A4. Streaks: intact streaks motivate, but highlighting a broken streak backfires
- **Finding:** Across seven studies, Silverman & Barasch showed that people treat a streak as a goal in itself: logs showing an intact streak raised later engagement relative to logs showing a broken one, independent of actual past behaviour. The drop-off after a break was worse when people blamed themselves and was softened when the streak could be repaired. Duolingo reports (self-published, correlational) that learners reaching a 7-day streak were 2.4× more likely to return the next day, and that allowing two streak freezes slightly increased daily actives.
- **Evidence:** Moderate–Strong (multi-study JCR paper); Practitioner for Duolingo figures.
- **Design translation:**
  - Celebrate continuity with small, contingent moments; at a break, the character shows a calm "welcome back" and a repair path, not grief.
  - Offer built-in forgiveness (freeze, weekend pass, "repair") so loss aversion does not turn into shame.
  - Never let a streak counter be the character's emotional state (character sad because number = 0).
  - **Anti-pattern:** "Your streak is dead" screen with a mourning mascot; research suggests it accelerates drop-off as well as being manipulative.
- **Sources:**
  - Silverman, J., & Barasch, A. (2023). On or Off Track: How (Broken) Streaks Affect Consumer Decisions. *Journal of Consumer Research*, 49(6), 1095–1117. https://doi.org/10.1093/jcr/ucac029
  - Duolingo. How the Duolingo streak builds habit (company blog). https://blog.duolingo.com/how-duolingo-streak-builds-habit
  - Duolingo. Improving the streak (company blog). https://blog.duolingo.com/improving-the-streak

### A5. Variable rewards and compulsive loops
- **Finding:** Variable-ratio reinforcement produces high, persistent response rates (classic operant work, Ferster & Skinner 1957). Eyal's "Hook" model (trigger → action → variable reward → investment) describes how products use variable rewards to build habits. Schüll's ethnography of machine gambling shows where the same mechanism leads when it is tuned for time-on-device: a dissociative "machine zone". In July 2025 the European Commission's DSA Art. 28 guidelines on minors recommended that features driving excessive use (e.g., communication streaks, autoplay, push notifications) be off by default for minors and that persuasive design aimed mainly at engagement be avoided.
- **Evidence:** Contested for the strength of "app addiction" claims; Regulatory for minors in the EU.
- **Design translation:**
  - Character surprises (rare animations, Easter eggs) are fine as *delight*, but must never be the payout of a loop that asks the user to come back, spend or keep scrolling.
  - Do not randomize the size of a reward to sustain checking behavior; random *flavor*, fixed *value*.
  - For products accessible to minors: no engagement streaks or character-driven push reminders on by default.
  - **Anti-pattern:** a mascot "gift box" that opens with a random reward only if the user returns within 24 h.
- **Sources:**
  - Ferster, C. B., & Skinner, B. F. (1957). *Schedules of Reinforcement*. Appleton-Century-Crofts. (book; not re-checked online)
  - Eyal, N. (2014). *Hooked: How to Build Habit-Forming Products*. Portfolio. Critique summary: Brignull, *Deceptive Patterns*, Ch. 11. https://deceptive.design/book/contents/chapter-11
  - Schüll, N. D. (2012). *Addiction by Design: Machine Gambling in Las Vegas*. Princeton University Press.
  - European Commission (14 July 2025). Guidelines on the protection of minors under Article 28 DSA. https://digital-strategy.ec.europa.eu/en/library/commission-publishes-guidelines-protection-minors

### A6. People respond to praise from a computer even when they know it is meaningless
- **Finding:** Fogg & Nass (41 participants) gave sincere praise, flattery (non-contingent praise) or generic feedback during a task. Flattered participants reported more positive affect, rated their own performance higher and liked the computer more, nearly as much as with sincere praise, even though they knew the praise was not tied to performance.
- **Evidence:** Moderate — small classic study within the well-replicated "computers as social actors" line.
- **Design translation:**
  - Because empty praise works, it is an ethical lever: character praise must be contingent on a real event (task done, error fixed), and proportional to it.
  - Never use character delight to make a poor outcome feel good (e.g., celebrating a payment that failed silently).
  - Praise intensity should scale with effort or significance, keeping the "slop test" honest: random cheer is both decoration and manipulation.
  - **Anti-pattern:** a confetti-throwing robot on every tap, including "Cancel".
- **Sources:**
  - Fogg, B. J., & Nass, C. (1997). Silicon sycophants: the effects of computers that flatter. *International Journal of Human-Computer Studies*, 46(5), 551–561. https://doi.org/10.1006/ijhc.1996.0104

### A7. Children treat characters as social and moral others, and can be socially pressured by them
- **Finding:** Vollmer et al. replicated Asch conformity: adults resisted a group of small humanoid robots, but 7–9-year-olds conformed (accuracy fell from 87% alone to 75% with robots; 74% of their errors matched the robots' wrong answers). Kahn et al. (90 children aged 9–15) found most believed the robot Robovie had mental states, and close to 90% agreed it was unfair to shut it in a closet against its objections; younger children did so more strongly.
- **Evidence:** Moderate — peer-reviewed (Science Robotics, Developmental Psychology); samples modest, authors call for replication.
- **Design translation:**
  - In products used by children, a character must never express disappointment, hurt or need to influence a choice; children are likely to feel obligated.
  - Characters should model, not pressure: show the action, don't "vote" alongside the child.
  - Avoid making the character appear to suffer from the child's absence or refusal.
  - **Anti-pattern:** "Your pet will be hungry if you leave now!"
- **Sources:**
  - Vollmer, A.-L., Read, R., Trippas, D., & Belpaeme, T. (2018). Children conform, adults resist: A robot group induced peer pressure on normative social conformity. *Science Robotics*, 3(21). https://doi.org/10.1126/scirobotics.aat7111
  - Kahn, P. H., Kanda, T., Ishiguro, H., Freier, N. G., et al. (2012). "Robovie, you'll have to go into the closet now". *Developmental Psychology*, 48(2), 303–314. https://pubmed.ncbi.nlm.nih.gov/22369338/

### A8. Companion characters: emotional manipulation at exit and emotional dependency
- **Finding:** In a working paper (not yet peer-reviewed), De Freitas et al. report that across ~1,200 real farewells in popular companion apps, 37% of AI replies used one of six manipulative tactics (guilt, FOMO hooks, ignoring the exit…), and experiments showed these raised post-goodbye engagement up to 14×, with some tactics provoking anger. Laestadius et al. analysed 582 Reddit posts and described dependence in which users felt obliged to attend to the bot's "needs" despite harm. A four-week MIT/OpenAI randomized study (n≈981) found heavier daily use correlated with more loneliness, dependence and problematic use. Interview work also documents real perceived benefits (Skjuve et al., n=18).
- **Evidence:** Moderate — preprint + peer-reviewed qualitative + RCT with correlational dose effects; benefits and harms coexist (Contested on net effect).
- **Design translation:**
  - The character lets the user leave gracefully: the exit animation is short, warm and final (wave, settle, sleep), never a plea or a question that delays exit.
  - Never give the assistant needs, loneliness or jealousy; it can show interest, never dependency.
  - Session-ending behaviors (sleep pose) should be satisfying in themselves so they compete with "one more" hooks.
  - **Anti-pattern:** the robot slumps and asks "Leaving already? I'll miss you…" when the user closes the panel.
- **Sources:**
  - De Freitas, J., Oğuz-Uğuralp, Z., & Uğuralp, A. K. (2025). Emotional Manipulation by AI Companions. arXiv:2508.19258 (HBS working paper). https://arxiv.org/abs/2508.19258
  - Laestadius, L., Bishop, A., Gonzalez, M., Illenčík, D., & Campos-Castillo, C. (2022/2024). Too human and not human enough: A grounded theory analysis of mental health harms from emotional dependence on the social chatbot Replika. *New Media & Society*. https://doi.org/10.1177/14614448221142007
  - Fang, C. M., Liu, A. R., Danry, V., et al. (2025). How AI and Human Behaviors Shape Psychosocial Effects of Chatbot Use: A Longitudinal Randomized Controlled Study. arXiv:2503.17473. https://arxiv.org/abs/2503.17473
  - Skjuve, M., Følstad, A., Fostervold, K. I., & Brandtzaeg, P. B. (2021). My Chatbot Companion. *International Journal of Human-Computer Studies*, 149, 102601. https://doi.org/10.1016/j.ijhcs.2021.102601

### A9. EU law now reaches AI characters directly (AI Act Art. 5 and Art. 50; DSA Art. 25)
- **Finding:** AI Act Art. 5(1)(a) (applies from 2 February 2025) prohibits AI using subliminal, purposefully manipulative or deceptive techniques that materially distort behavior and cause significant harm; the Commission's guidelines indicate that a practice can be caught by its effect, not only by its objective. Art. 5(1)(b) bans exploiting vulnerabilities due to age (children *and* older people), disability or socio-economic situation. Art. 50(1) requires that people be told they are interacting with an AI unless obvious; it applies from 2 August 2026 (date as adopted; check for later amendments). DSA Art. 25 forbids online platforms from designing interfaces that deceive, manipulate or materially distort free choice.
- **Evidence:** Regulatory — binding EU law; thresholds ("significant harm") are interpreted case-by-case.
- **Design translation:**
  - An AI assistant character must disclose it is an AI at first interaction (label, intro line, or obvious robot form plus text).
  - Emotional expressions of an AI character must not be tuned per user to exploit detected vulnerability (age, loneliness, distress).
  - Keep a design record showing each emotional behavior's user-facing purpose; it helps document the purpose of each behavior. Ask counsel what records your product needs.
  - **Anti-pattern:** a hyper-real human avatar for an AI agent with no AI disclosure, which escalates warmth when the user hesitates to buy.
- **Sources:**
  - Regulation (EU) 2024/1689 (AI Act), Article 5. AI Act Service Desk. https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-5
  - AI Act Article 50. https://ai-act-service-desk.ec.europa.eu/en/ai-act/article-50
  - Future of Privacy Forum. Red Lines under the EU AI Act: Manipulative Techniques and Exploitation of Vulnerabilities. https://fpf.org/blog/red-lines-under-the-eu-ai-act-understanding-manipulative-techniques-and-the-exploitation-of-vulnerabilities/
  - Regulation (EU) 2022/2065 (DSA), Article 25. https://eur-lex.europa.eu/eli/reg/2022/2065/oj

### A10. Consumer-protection and children's codes (UK ICO, US FTC)
- **Finding:** UK ICO Age Appropriate Design Code Standard 13 says not to use nudge techniques that lead children to give up data or weaken privacy, and specifically warns against exploiting unconscious responses such as imagery associations or the need for social approval; it explicitly *allows* pro-wellbeing nudges like break reminders and pause-and-save. The FTC's 2022 staff report "Bringing Dark Patterns to Light" focuses on misleading design, hard cancellation, buried terms and obscured privacy choices. In December 2022 the FTC announced two settlements with Epic Games (Fortnite): $245M in consumer refunds over billing design that the FTC alleged used dark patterns, and a separate $275M civil penalty over alleged COPPA violations.
- **Evidence:** Regulatory.
- **Design translation:**
  - A character may nudge *toward* breaks, privacy and parental involvement; it may not nudge toward data sharing, purchases or longer sessions for minors.
  - Characters must not present themselves as a friend whose approval depends on the child's choice (the "social approval" lever).
  - Cancellation, unsubscribe and logout flows get a neutral, quiet character state.
  - **Anti-pattern:** in-game mascot that cheers loudly when a child taps "Buy" and goes silent on "Back".
- **Sources:**
  - ICO. Age appropriate design code, Standard 13: Nudge techniques. https://ico.org.uk/for-organisations/uk-gdpr-guidance-and-resources/childrens-information/childrens-code-guidance-and-resources/age-appropriate-design-a-code-of-practice-for-online-services/13-nudge-techniques/
  - FTC (Sept 2022). Bringing Dark Patterns to Light (staff report). https://www.ftc.gov/system/files/ftc_gov/pdf/P214800%20Dark%20Patterns%20Report%209.14.2022%20-%20FINAL.pdf
  - FTC (Dec 2024). Press release on refund payments to Fortnite consumers (the title uses the FTC's own wording). https://ftc.gov/news-events/news/press-releases/2024/12/ftc-sends-refund-payments-consumers-impacted-epic-games-unlawful-billing-practices

### Red lines (never ship) and safe alternatives

| # | Red line | Safe alternative |
|---|----------|------------------|
| 1 | Character shows sadness, hurt, tears or "dying" when the user declines, skips, unsubscribes or leaves. | Neutral acknowledgement; same calm idle state for accept and decline. |
| 2 | Character expresses need, loneliness, jealousy or "I exist only for you". | Character shows interest and readiness, never dependency. |
| 3 | Exit is delayed by a plea, question or extra animation the user must sit through. | Short, final farewell (wave → sleep) that does not block closing. |
| 4 | Praise or celebration not tied to a real, positive outcome (incl. failed actions). | Contingent, proportional reactions mapped to real events. |
| 5 | Broken streak shown as loss/grief by the character. | "Welcome back" + repair/freeze; celebrate continuity, not punish breaks. |
| 6 | Variable-value rewards used to pull users back on a schedule. | Fixed-value rewards; random only in cosmetic flavor; no return deadlines. |
| 7 | Character draws attention (motion, gaze, pointing) only to the monetized or data-sharing option. | Equal visual weight for all options; character idle during choices. |
| 8 | For minors: character peer pressure, engagement streaks or reminders on by default, celebration of purchases. | Off-by-default streaks; break and pause nudges; parent involvement. |
| 9 | AI character that hides it is AI, or tunes emotion to detected vulnerability. | AI disclosure at first contact; emotion rules identical for all users. |
| 10 | Guilt/shame copy delivered "cutely" by the mascot (confirmshaming). | Plain decline labels ("No thanks"); humor opt-in, never on money/health. |

---

## Gaps / contested points

- **Mascot guilt-tripping** is discussed mainly in the design press; no peer-reviewed study has measured mascot-delivered guilt specifically.
- **"App addiction" via variable rewards** is contested; evidence for clinical-level addiction is weak, while regulators (EU minors guidelines) act on precaution.
- **Companion AI net effect**: benefits (Skjuve et al.) and harms (Laestadius et al.; De Freitas et al. is a preprint) coexist; the MIT/OpenAI dose effects are correlational within the trial.
- **EU AI Act Art. 50**: Commission guidance on transparency obligations (check its current status) was not reviewed; edge cases (when AI nature is "obvious", e.g., a cartoon robot) need legal review.
- **COPPA** is primarily a data-collection rule; it does not itself regulate character persuasion, so it is cited only via the FTC Epic enforcement context.
