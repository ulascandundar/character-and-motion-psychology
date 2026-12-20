# AI assistant presence: states, timing, embodiment, trust

## Contents

- **A. Timing and turn-taking**
  - 1. Humans answer in ~200 ms, everywhere
  - 2. Silence is not neutral: long gaps read as "no" or "trouble"
  - 3. Machine turn-taking fails at end-of-turn detection, interruptions and delay
  - 4. Contingent backchannels make a listener feel attentive
  - 5. Looking away while "thinking" reads as thought, and holds the floor
- **B. Waiting, streaming and showing work**
  - 6. Dynamic response delays raise humanness — for novices, not experts
  - 7. Typing indicators: a social cue that only works for some users
  - 8. For LLMs, instant answers can seem less thoughtful — but long waits erode trust
  - 9. Labor illusion: showing real work makes waits feel worth it
- **C. Anthropomorphism, embodiment and trust**
  - 10. People respond socially to machines automatically (CASA) — and the ELIZA effect is old
  - 11. Behavior compensates for looks (and vice versa) — but cues create expectancy violations
  - 12. Anthropomorphism backfires when users arrive angry
  - 13. Faces in interfaces help a little, mostly on ratings, not performance
  - 14. The uncanny valley of mind: simulated feeling is creepier than a humanlike look
- **D. Uncertainty, errors and calibrated trust**
  - 15. Hedging in first person reduces over-reliance; explanations can increase it
  - 16. Breakdowns: forewarn, then recover with apology / compensation / options
- **E. Guidelines, state languages and the Clippy lesson**
  - 17. Human-AI guidelines: make capability, timing and state explicit
  - 18. Platform state languages: few, distinct, truthful states
  - 19. Clippy: the lesson is timing and interruption, not the paperclip
  - 20. Companion risk: more use, more dependence (brief)
- **State model (proposed)**
- **Gaps / contested points**


Scope: how an AI assistant (avatar, orb, robot, chat persona) should look and behave while idle, attending, listening, thinking, speaking, uncertain and erring, and how embodiment and humanlike cues shape trust. Thesis check: the research mostly supports "aliveness from contingent, meaningful behavior" — and adds a hard constraint: every humanlike cue raises expectations, and expectation violations are punished.

Citation status: every source below was located (title, authors, venue, year, URL) in December 2026. Where only the abstract or secondary summaries were read, the finding says so. Nothing is quoted beyond short phrases. All DOIs were resolved against Crossref in December 2026.

---

## A. Timing and turn-taking

### 1. Humans answer in ~200 ms, everywhere
- **Finding:** Across 10 languages from five continents, speakers avoid overlap and minimise silence; the cross-language turn gap clusters around ~200 ms, and language means sit within ~250 ms of the cross-language mean. Because a reply is planned during the partner's turn, a 200 ms gap is only possible when listeners predict the end of the turn. Users therefore judge any assistant against a fast, universal baseline.
- **Evidence:** Strong — large comparative corpus study in PNAS; widely replicated in turn-taking literature.
- **Design translation:**
  - Separate *acknowledgement latency* from *answer latency*: the presence must visibly register the end of the user's turn within ~200–300 ms (e.g., the listening shape settles/inhales), even if the answer takes seconds.
  - Begin the "attending → thinking" transition on a predicted end-of-turn (falling pitch, completed sentence), not after a fixed silence timeout; reverse it silently if the user continues.
  - Use the gap itself as a design material: a tiny anticipatory motion just before speech (an "intake") marks that the floor is being taken.
  - **Anti-pattern:** a static orb that only changes once the server responds, leaving 1–3 s of "dead" presence after the user stops talking.
- **Sources:** Stivers, T., Enfield, N. J., Brown, P., et al. (2009). Universals and cultural variation in turn-taking in conversation. *PNAS*, 106(26), 10587–10592. https://doi.org/10.1073/pnas.0903616106 (open: https://pmc.ncbi.nlm.nih.gov/articles/PMC2705608) · Levinson, S. C., & Torreira, F. (2015). Timing in turn-taking and its implications for processing models of language. *Frontiers in Psychology*, 6, 731. https://www.frontiersin.org/articles/10.3389/fpsyg.2015.00731

### 2. Silence is not neutral: long gaps read as "no" or "trouble"
- **Finding:** In telephone corpora, responses after gaps of ≥700 ms were clearly more often dispreferred (refusals, disagreements) than preferred ones. In a perception experiment, each step of silence (0 → 600 → 1200 ms) made listeners judge a speaker as less willing to comply and less in agreement. A slow assistant therefore does not just feel slow; it can feel reluctant, doubtful or broken.
- **Evidence:** Strong (conversation analysis + controlled perception study); transfer to machines is inferred, not directly tested.
- **Design translation:**
  - If the answer will exceed ~700 ms, fill the gap with a *truthful* state change (thinking) rather than leaving silence that users read as hesitation.
  - Do not use a "hesitant" animation for routine latency; reserve hesitancy signals for genuine low confidence so the cue stays meaningful.
  - For voice, a short acknowledgement token ("Okay —") tied to real processing beats silence, but only when the turn really leaves the device.
  - **Anti-pattern:** randomised "human-like" pauses before every answer; users interpret delay socially, so a gratuitous pause before a confident answer sends a mixed signal.
- **Sources:** Kendrick, K. H., & Torreira, F. (2015). The timing and construction of preference: A quantitative study. *Discourse Processes*, 52(4), 255–289. https://doi.org/10.1080/0163853X.2014.955997 (open: https://eprints.whiterose.ac.uk/116177) · Roberts, F., Francis, A. L., & Morgan, M. (2006). The interaction of inter-turn silence with prosodic cues in listener perceptions of "trouble" in conversation. *Speech Communication*, 48(9), 1079–1093. https://doi.org/10.1016/j.specom.2006.02.001

### 3. Machine turn-taking fails at end-of-turn detection, interruptions and delay
- **Finding:** Skantze's review identifies frequent interruptions and long response delays as the typical failures of voice assistants and social robots. Humans coordinate turns with multimodal cues — prosody, breathing, gaze, gesture — and systems that predict turn ends and generate their own turn-yielding cues do better than silence-timeout systems. Practitioner voice-agent guidance converges on: stop audio immediately on barge-in, cancel in-flight generation, and keep what the user actually heard in context.
- **Evidence:** Strong for the review; Practitioner for barge-in implementation specifics (vendor guidance, no controlled studies cited).
- **Design translation:**
  - Barge-in must be *visible* within a frame or two: the speaking animation collapses toward listening the instant user speech is detected, not after the TTS buffer drains.
  - Give the assistant turn-yielding cues at the end of its own speech (motion settles, "eyes" return to the user/attending pose) so users know the floor is theirs.
  - Show a distinct "still listening, you paused" sub-state during mid-sentence pauses so users are not rushed.
  - **Anti-pattern:** a speaking animation that keeps pulsing after the user interrupts — the presence ignores the human, which is the opposite of contingency.
- **Sources:** Skantze, G. (2021). Turn-taking in conversational systems and human-robot interaction: A review. *Computer Speech & Language*, 67, 101178. https://doi.org/10.1016/j.csl.2020.101178 · Picovoice (n.d.). Voice UX: Latency, turn-taking, and barge-in (practitioner guide). https://picovoice.ai/guide/voice-agents/voice-ux-latency-turn-taking/

### 4. Contingent backchannels make a listener feel attentive
- **Finding:** Children telling stories to two robots preferred the one whose nods, gaze and vocal backchannels were timed by a prosody-based model of backchannel opportunities, rating it a more attentive listener; a companion study reports more gaze toward and more energetic speech to the contingent robot. The benefit came from *timing tied to the speaker's cues*, not from the amount of backchanneling.
- **Evidence:** Moderate — controlled HRI study, child population, small samples; consistent with adult turn-taking literature.
- **Design translation:**
  - During listening, drive micro-responses (a subtle nod/bob, brightness tick) from detected prosodic boundaries in the user's speech, not from a loop.
  - Keep backchannels low-amplitude and sparse; they acknowledge, they do not interrupt.
  - Let audio level drive only the *amplitude* channel; let semantics/prosody drive discrete acknowledgements — two channels, two meanings.
  - **Anti-pattern:** the "audio-reactive blob" that mirrors microphone volume — it looks alive but is a VU meter; it reacts to noise and coughs identically to meaning.
- **Sources:** Park, H. W., Gelsomini, M., Lee, J. J., & Breazeal, C. (2017). Telling stories to robots: The effect of backchanneling on a child's storytelling. *HRI '17*, 100–108. https://www.media.mit.edu/publications/telling-stories-to-robots-the-effect-of-backchanneling-on-a-child-s-storytelling (PDF: https://doi.org/10.1145/2909824.3020245)

### 5. Looking away while "thinking" reads as thought, and holds the floor
- **Finding:** On a NAO robot, purposeful gaze aversions timed like human ones (looking away while formulating, returning to mutual gaze to yield) were perceived as intentional, made the robot seem more thoughtful and helped it hold or yield the conversational floor (n = 30). The authors' earlier virtual-agent work found similar "thinking" attributions and more user disclosure.
- **Evidence:** Moderate — controlled HRI studies, small samples, two embodiments.
- **Design translation:**
  - For a character with eyes/face direction, the thinking state can be an aversion (glance up/aside) rather than a spinner; return gaze to the user exactly when the answer begins.
  - For an abstract orb, translate the same grammar: contract/turn inward while thinking, open outward toward the user when speaking.
  - Use aversion length to *honestly* scale with expected processing time; a long aversion before a trivial answer is theatre.
  - **Anti-pattern:** constant direct stare during long processing — reads as frozen or as pressure, and gives no "working" signal.
- **Sources:** Andrist, S., Tan, X. Z., Gleicher, M., & Mutlu, B. (2014). Conversational gaze aversion for humanlike robots. *HRI '14*, 25–32. https://doi.org/10.1145/2559636.2559666 (abstract: https://www.microsoft.com/en-us/research/?p=557574)

---

## B. Waiting, streaming and showing work

### 6. Dynamic response delays raise humanness — for novices, not experts
- **Finding:** In an online experiment, chatbot delays scaled to message length/complexity (vs. instant replies) increased perceived humanness and social presence and raised satisfaction (ECIS 2018). The extended lab study (N = 202) found the effect splits by experience: delay helped novices' social-presence perceptions but hurt experienced chatbot users. The authors warn against one-size-fits-all timing.
- **Evidence:** Moderate — two controlled studies by one group; moderator effect is the important part.
- **Design translation:**
  - Scale any presence pacing to the *content* (length/complexity), never a constant artificial delay.
  - Let familiarity shorten ceremony: first sessions can show fuller state transitions; returning users get faster, terser transitions.
  - Offer the content as soon as it exists; use pacing on the *presence* animation, not by withholding text.
  - **Anti-pattern:** a fixed 1.5 s "typing" theatre on every reply to seem human — experienced users perceive it as wasted time.
- **Sources:** Gnewuch, U., Morana, S., Adam, M. T. P., & Maedche, A. (2018). Faster is not always better: Understanding the effect of dynamic response delays in human-chatbot interaction. *ECIS 2018*. https://aisel.aisnet.org/ecis2018_rp/113/ · Gnewuch, U., Morana, S., Adam, M. T. P., & Maedche, A. (2022). Opposing effects of response time in human–chatbot interaction. *Business & Information Systems Engineering*, 64(6), 773–791. https://doi.org/10.1007/s12599-022-00755-x

### 7. Typing indicators: a social cue that only works for some users
- **Finding:** Graphical typing indicators increased the perceived social presence of a chatbot, but in preliminary results only for novice users; the effect depended on indicator design and prior experience. A later 2×2 experiment (N = 228) found that adding human-like typing errors did not raise perceived humanness or satisfaction.
- **Evidence:** Moderate/preliminary — short-paper results; consistent with finding 6.
- **Design translation:**
  - Treat "typing…" as a *state signal* (the assistant has the floor), not as an impersonation of human typing.
  - Prefer an indicator that encodes real progress (e.g., tool step names, source counts) over generic bouncing dots once wait exceeds ~1 s.
  - Never fake human fallibility (typos, self-corrections) to seem real.
  - **Anti-pattern:** three bouncing dots that keep bouncing after an error or timeout — a state that lies.
- **Sources:** Gnewuch, U., Morana, S., Adam, M. T. P., & Maedche, A. (2018). "The chatbot is typing…" – The role of typing indicators in human-chatbot interaction. *SIGHCI 2018 Proceedings*, 14. https://aisel.aisnet.org/sighci2018/14/

### 8. For LLMs, instant answers can seem less thoughtful — but long waits erode trust
- **Finding:** A controlled study varying time-to-first-token at 2, 9 and 20 s found users' interaction behaviour was robust to latency, but answers delivered at 2 s were rated less thoughtful and less useful than those at 9–20 s; users attributed delay to deliberation, though long waits sometimes tipped into frustration and reliability doubts. A separate systems paper argues TTFT governs the first impression while token speed only needs to match reading speed.
- **Evidence:** Moderate/emerging — CHI 2026 paper (abstract read; N not checked); the TTFT/reading-speed claim is a systems QoE argument.
- **Design translation:**
  - The presence should make visible *what* the time is spent on (searching, reading 6 sources, drafting) so perceived deliberation is earned, not inferred.
  - Stream text at around reading speed; faster streaming adds no perceived value, slower feels laggy.
  - Escalate the thinking state at thresholds (e.g., ~1 s, ~3–5 s, ~10 s) with new information each time, plus a cancel affordance.
  - **Anti-pattern:** deliberately slowing answers to look smart — the study itself flags latency as an ethically loaded design variable.
- **Sources:** Tan, F. F.-Y., Messerschmidt, M. A., Yin, W., & Nov, O. (2026). The impact of response latency and task type on human-LLM interaction and perception. *CHI '26*. https://doi.org/10.1145/3772318.3790716 (preprint: https://arxiv.org/abs/2604.06183) · Liu, J., et al. (2024). Andes: Defining and enhancing quality-of-experience in LLM-based text streaming services. arXiv:2404.16283. https://arxiv.org/abs/2404.16283

### 9. Labor illusion: showing real work makes waits feel worth it
- **Finding:** Across experiments in travel search and online dating, people who watched a site visibly do the work (e.g., listing each airline being searched) valued the result more and could prefer a slower transparent site to an instant opaque one, even with identical results. Follow-up work shows operational transparency also creates reciprocity and appreciation for the producer. Secondary sources report waits up to ~60 s were tolerated with transparency; exact figures not re-verified.
- **Evidence:** Strong for the core effect (Management Science, multiple studies); the AI-specific transfer is inferred.
- **Design translation:**
  - The thinking state should name concrete steps the system is actually executing (tool calls, retrieved documents), in order, as they happen.
  - Make shown steps *legible but skippable*: a one-line live step label, expandable to details.
  - When the work finishes faster than the step list would take to show, skip the show — transparency, not theatre.
  - **Anti-pattern:** fake "Analyzing… Thinking deeply… Finalizing…" labels on a timer; once users notice, every future step label loses credibility (and see finding 15 on reliance).
- **Sources:** Buell, R. W., & Norton, M. I. (2011). The labor illusion: How operational transparency increases perceived value. *Management Science*, 57(9), 1564–1579. https://doi.org/10.1287/mnsc.1110.1376 · Buell, R. W., Kim, T., & Tsay, C.-J. (2017). Creating reciprocal value through operational transparency. *Management Science*, 63(6), 1673–1695. https://doi.org/10.1287/mnsc.2015.2411

---

## C. Anthropomorphism, embodiment and trust

### 10. People respond socially to machines automatically (CASA) — and the ELIZA effect is old
- **Finding:** Nass and Moon's review shows people apply gender stereotypes, politeness, reciprocity and personality attributions to computers mindlessly, even while knowing machines have no feelings. Weizenbaum observed the same with ELIZA's minimal pattern matching in 1966. Social presence is therefore cheap to trigger; the design question is not "how to add it" but "what expectations it creates".
- **Evidence:** Strong — decades of replicated experiments; some later CASA replications show weaker effects with modern, familiar tech.
- **Design translation:**
  - Assume any face, name, voice or first-person "I" will be read as a social actor; budget those cues deliberately.
  - Use reciprocity honestly: the assistant acknowledging user corrections ("got it — using your date") is a social cue that also carries information.
  - Keep the presence's personality consistent across states; inconsistency reads as a different "person".
  - **Anti-pattern:** stacking every humanlike cue (face + name + emoji + human voice + "I feel") because it tests well in a first impression.
- **Sources:** Nass, C., & Moon, Y. (2000). Machines and mindlessness: Social responses to computers. *Journal of Social Issues*, 56(1), 81–103. https://doi.org/10.1111/0022-4537.00153 · Nass, C., Steuer, J., & Tauber, E. R. (1994). Computers are social actors. *CHI '94*, 72–78. https://doi.org/10.1145/191666.191703 · Weizenbaum, J. (1966). ELIZA — a computer program for the study of natural language communication between man and machine. *Communications of the ACM*, 9(1), 36–45. https://doi.org/10.1145/365153.365168

### 11. Behavior compensates for looks (and vice versa) — but cues create expectancy violations
- **Finding:** In a 2×2×2 experiment (N = 141), a highly anthropomorphic avatar compensated for low message interactivity, and high message interactivity compensated for a non-anthropomorphic look. When the bot was labelled human but behaved with low interactivity, an expectancy-violation effect appeared; users were pleasantly surprised when a plain-looking bot proved highly interactive.
- **Evidence:** Moderate — single well-cited experiment; mechanism (expectancy violation) is well established.
- **Design translation:**
  - Spend the budget on *contingent behaviour* (it remembers, references what you just did, reacts to your action) rather than on facial realism.
  - Under-promise visually: a modest, abstract presence that over-delivers in responsiveness beats a lifelike face that under-delivers.
  - Match the presence's visual sophistication to the assistant's real capability tier.
  - **Anti-pattern:** a hyper-real human face on a narrow FAQ bot.
- **Sources:** Go, E., & Sundar, S. S. (2019). Humanizing chatbots: The effects of visual, identity and conversational cues on humanness perceptions. *Computers in Human Behavior*, 97, 304–316. https://doi.org/10.1016/j.chb.2019.01.020

### 12. Anthropomorphism backfires when users arrive angry
- **Finding:** Across a large field dataset from a telecom company and four experiments, a more humanlike chatbot lowered satisfaction, firm evaluation and purchase intention *for customers who were already angry*, but not for others. The mechanism is inflated expectations of efficacy that the bot then violates; explicitly lowering expectations beforehand reduced the penalty.
- **Evidence:** Strong — multi-method, field + experiments, Journal of Marketing.
- **Design translation:**
  - Make expressiveness context-dependent: in complaint, error-recovery or payment-failure flows, the presence should become calmer, flatter and more instrument-like.
  - Never show playful/cute idle behaviour adjacent to a failure or a frustrated user message; detect frustration and switch to a neutral state.
  - State capability limits up front in high-stakes flows ("I can check status and open a request; I can't issue refunds").
  - **Anti-pattern:** a waving, smiling mascot greeting a user who just hit "payment failed".
- **Sources:** Crolic, C., Thomaz, F., Hadi, R., & Stephen, A. T. (2022). Blame the bot: Anthropomorphism and anger in customer–chatbot interactions. *Journal of Marketing*, 86(1), 132–148. https://doi.org/10.1177/00222429211045687 (open: https://ora.ox.ac.uk/objects/uuid:73d46bba-35d1-465c-be00-aa6f4f4ccb84)

### 13. Faces in interfaces help a little, mostly on ratings, not performance
- **Finding:** A meta-analysis (46 studies reviewed, 25 meta-analysed) found adding a human-like face to an interface produced a small positive effect (~2.5% of variance), larger on subjective ratings than on behavioural outcomes such as task performance or memory; increasing animation realism had smaller effects than simply having an agent. Lester et al.'s "persona effect" found even a muted lifelike pedagogical agent was rated helpful and credible by 100 middle-school students. A 108-sample meta-analysis (N = 11,053) of service robots/chatbots found anthropomorphism helps perceived usefulness and ease of use but depends on context and service type.
- **Evidence:** Strong for "small and mostly subjective"; Moderate for persona effect (affective ratings, 1997 tech).
- **Design translation:**
  - Do not justify a character by productivity claims; justify it by legibility of state and emotional tone.
  - "Muted" works: low-amplitude, well-timed behaviour captures most of the persona benefit.
  - Put realism effort into *when* the character moves, not how detailed it looks.
  - **Anti-pattern:** a large always-animated agent occupying content space to "boost engagement".
- **Sources:** Yee, N., Bailenson, J. N., & Rickertsen, K. (2007). A meta-analysis of the impact of the inclusion and realism of human-like faces on user experiences in interfaces. *CHI '07*, 1–10. https://doi.org/10.1145/1240624.1240626 · Lester, J. C., Converse, S. A., Kahler, S. H., Barlow, S. T., Stone, B. A., & Bhogal, R. S. (1997). The persona effect: Affective impact of animated pedagogical agents. *CHI '97*, 359–366. https://doi.org/10.1145/258549.258797 · Blut, M., Wang, C., Wünderlich, N. V., & Brock, C. (2021). Understanding anthropomorphism in service provision: A meta-analysis of physical robots, chatbots, and other AI. *JAMS*, 49, 632–658. https://doi.org/10.1007/s11747-020-00762-y

### 14. The uncanny valley of mind: simulated feeling is creepier than a humanlike look
- **Finding:** In a VR study (N = 92), the same avatar conversation was rated eerier when participants believed the empathic dialogue was autonomously generated by an AI than when told it was human-driven or scripted — with no difference in perceived human likeness. The threat comes from a machine appearing to *have* emotions/social cognition. Separately, naming and voicing an autonomous car increased trust and reduced blame after an accident, showing mind cues also shift responsibility judgments.
- **Evidence:** Moderate — single lab study for uncanny mind; Strong-ish for anthropomorphism→trust (JESP simulator study), but that trust is not necessarily calibrated.
- **Design translation:**
  - Let the presence express *attention and state* (I'm listening, I'm working, I'm not sure) rather than *feelings* (I'm so happy for you!).
  - Emotional colouring should mirror the task outcome (a success settle) rather than claim an inner emotional life.
  - Avoid using anthropomorphism to deflect blame; an error state should own the error, not look cute.
  - **Anti-pattern:** an assistant avatar that tears up or "feels sad" when the user is sad.
- **Sources:** Stein, J.-P., & Ohler, P. (2017). Venturing into the uncanny valley of mind — The influence of mind attribution on the acceptance of human-like characters in a virtual reality setting. *Cognition*, 160, 43–50. https://doi.org/10.1016/j.cognition.2016.12.010 · Waytz, A., Heafner, J., & Epley, N. (2014). The mind in the machine: Anthropomorphism increases trust in an autonomous vehicle. *Journal of Experimental Social Psychology*, 52, 113–117. https://doi.org/10.1016/j.jesp.2014.01.005

---

## D. Uncertainty, errors and calibrated trust

### 15. Hedging in first person reduces over-reliance; explanations can increase it
- **Finding:** In a pre-registered experiment (N = 404) on medical questions, first-person uncertainty ("I'm not sure, but…") lowered agreement with the AI and raised users' accuracy, partly by reducing over-reliance on wrong answers; impersonal phrasing had weaker, non-significant effects. Confidence scores helped trust calibration in another study, whereas local explanations did not; and in human–AI teams, explanations increased acceptance of AI advice whether or not it was correct. Automation bias and complacency persist in experts and are not removed by training.
- **Evidence:** Strong — multiple controlled studies converging; automation-bias review in Human Factors.
- **Design translation:**
  - Give the presence a dedicated *uncertain* state distinct from *thinking*: visibly "less sure" (smaller, dimmer, a questioning tilt), shown only when model confidence is actually low.
  - Pair the uncertain state with an action (verify, see sources, ask a human), not just a mood.
  - Keep confident states visually *quiet*; avoid making certainty look celebratory, which inflates reliance.
  - **Anti-pattern:** a "reasoning" panel that always looks thorough regardless of correctness — it raises acceptance of wrong answers.
- **Sources:** Kim, S. S. Y., Liao, Q. V., Vorvoreanu, M., Ballard, S., & Vaughan, J. W. (2024). "I'm not sure, but…": Examining the impact of large language models' uncertainty expression on user reliance and trust. *FAccT '24*. https://doi.org/10.1145/3630106.3658941 (arXiv: https://arxiv.org/abs/2405.00623) · Zhang, Y., Liao, Q. V., & Bellamy, R. K. E. (2020). Effect of confidence and explanation on accuracy and trust calibration in AI-assisted decision making. *FAT* '20*, 295–305. https://doi.org/10.1145/3351095.3372852 · Bansal, G., Wu, T., Zhou, J., Fok, R., Nushi, B., Kamar, E., Ribeiro, M. T., & Weld, D. (2021). Does the whole exceed its parts? The effect of AI explanations on complementary team performance. *CHI '21*. https://doi.org/10.1145/3411764.3445717 · Parasuraman, R., & Manzey, D. H. (2010). Complacency and bias in human use of automation: An attentional integration. *Human Factors*, 52(3), 381–410. https://doi.org/10.1177/0018720810376055

### 16. Breakdowns: forewarn, then recover with apology / compensation / options
- **Finding:** In a scenario study (N = 317), a service robot's breakdown severely hurt evaluations, but forewarning about limitations and recovery strategies (apology, compensation, giving options) reduced the damage; relationally-oriented people responded best to apology. Setting expectations before first use of an imperfect AI scheduler significantly increased acceptance, and two versions with identical 50% accuracy produced very different perceived accuracy depending on which error type they avoided. Robots that made small errors were liked *more* (pratfall effect) without being judged less intelligent — yet a faulty robot's lower trust ratings did not stop people from complying with its odd requests.
- **Evidence:** Strong for forewarning/recovery; Moderate for pratfall (small HRI samples); the compliance result is a warning about ratings ≠ behaviour.
- **Design translation:**
  - Design the error state as a *recovery move*: own it briefly, then present 2–3 options (retry, edit, hand to human) as the dominant visual.
  - Forewarn in the idle/first-run presence (one honest line about what it can't do), so a later error confirms rather than betrays expectations.
  - A small, self-aware "oops" settle is acceptable for low-stakes slips; for consequential errors the presence goes neutral and serious.
  - **Anti-pattern:** a sad-face animation without a next step — emotional display substituting for recovery.
- **Sources:** Lee, M. K., Kiesler, S., Forlizzi, J., Srinivasa, S., & Rybski, P. (2010). Gracefully mitigating breakdowns in robotic services. *HRI '10*, 203–210. https://doi.org/10.1145/1734454.1734544 (PDF: https://minlee.ischool.utexas.edu/materials/Publication/2010-HRI-mitigating_breakdown.pdf) · Kocielnik, R., Amershi, S., & Bennett, P. N. (2019). Will you accept an imperfect AI? Exploring designs for adjusting end-user expectations of AI systems. *CHI '19*. https://doi.org/10.1145/3290605.3300641 · Mirnig, N., Stollnberger, G., Miksch, M., Stadler, S., Giuliani, M., & Tscheligi, M. (2017). To err is robot: How humans assess and act toward an erroneous social robot. *Frontiers in Robotics and AI*, 4, 21. https://doi.org/10.3389/frobt.2017.00021 · Salem, M., Lakatos, G., Amirabdollahian, F., & Dautenhahn, K. (2015). Would you trust a (faulty) robot? *HRI '15*, 141–148. https://doi.org/10.1145/2696454.2696497

---

## E. Guidelines, state languages and the Clippy lesson

### 17. Human-AI guidelines: make capability, timing and state explicit
- **Finding:** Amershi et al. distilled 18 guidelines validated with 49 practitioners across 20 AI products. Those relevant to presence: G1 make clear what the system can do; G2 how well; G3 time services based on context; G5 match social norms; G7/G8 efficient invocation and dismissal; G9 efficient correction; G10 scope services when in doubt; G11 make clear why; G17 global controls. Google PAIR adds: disclose that users are dealing with an algorithm, calibrate humanization to real capability, note that first-person "I" implies near-perfect understanding, and always offer a non-AI path when the AI fails.
- **Evidence:** Practitioner/Strong — research-derived and validated heuristics (guideline wording paraphrased from the paper's Table 1; abstract and partial list verified online).
- **Design translation:**
  - G3 → the presence must not animate for attention when the user is mid-task; idle should be near-static.
  - G8 → one gesture (swipe/tap outside) dismisses the presence and it *stays* dismissed; G17 → a global "quiet mode".
  - G10 → when unsure what the user wants, the presence offers a narrower suggestion instead of acting.
  - **Anti-pattern:** an assistant that re-surfaces after dismissal "to help".
- **Sources:** Amershi, S., Weld, D., Vorvoreanu, M., Fourney, A., Nushi, B., Collisson, P., Suh, J., Iqbal, S., Bennett, P., Inkpen, K., Teevan, J., Kikin-Gil, R., & Horvitz, E. (2019). Guidelines for human-AI interaction. *CHI '19*. https://doi.org/10.1145/3290605.3300233 (https://www.microsoft.com/en-us/research/publication/guidelines-for-human-ai-interaction/) · Microsoft HAX Toolkit. https://www.microsoft.com/en-us/haxtoolkit/ · Google PAIR (2019/2021). People + AI Guidebook, "Mental models" chapter. https://pair.withgoogle.com/chapter/mental-models/

### 18. Platform state languages: few, distinct, truthful states
- **Finding:** Amazon's Alexa device requirements mandate that products convey core attention states — Listening, Thinking, Speaking, Microphone on/off, Alerts, Notifications, Do Not Disturb — with visual and audio cues, warn that low-prominence indicators cannot convey them, allow the privacy (mic-off) indicator on a separate LED, and on screens use a single "voice chrome" that integrators must not duplicate or supplement. ChatGPT's voice mode uses one animated orb that is now also a floating in-chat element; Apple's Siri/Apple Intelligence uses an edge glow. Public docs for the latter two describe placement, not state semantics.
- **Evidence:** Practitioner — platform requirements (Amazon) and observed product patterns (OpenAI, Apple; state details unverified).
- **Design translation:**
  - Define a small closed set of states, each with a unique silhouette/motion signature distinguishable without colour (for accessibility and glanceability).
  - Privacy states (mic hot / off) get their own channel that never animates decoratively.
  - One presence per surface: do not add extra spinners or badges that compete with the assistant's own state.
  - **Anti-pattern:** a single generic "pulsing" animation reused for listening, thinking and speaking — users cannot tell whether to talk or wait.
- **Sources:** Amazon Developer. AVS UX Attention System & Functional requirements for AVS products. https://web.archive.org/web/20221230165010/https://developer.amazon.com/en-US/docs/alexa/alexa-voice-service/functional-requirements.html · https://developer.amazon.com/en-US/docs/alexa/alexa-auto/invoking-alexa.html · OpenAI Help Center. ChatGPT voice (formerly Voice mode FAQ; page moved, claim not re-checked). https://help.openai.com/en/articles/20001274-chatgpt-voice · TechCrunch (2024). OpenAI rolls out Advanced Voice Mode with more voices and a new look. https://techcrunch.com/2024/09/24/openai-rolls-out-advanced-voice-mode-with-more-voices-and-a-new-look

### 19. Clippy: the lesson is timing and interruption, not the paperclip
- **Finding:** Horvitz's mixed-initiative principles (from the Lumière/LookOut work that informed the Office '97 Assistant) name poor guessing of user goals and poor timing of action as core failure modes; they call for weighing the cost of interrupting, scoping service when uncertain, efficient dismissal, and continued learning. Luke Swartz's Stanford thesis on why users hated the paperclip points to loss of control and violations of human etiquette (e.g., interrupting with unsolicited letter-writing help) rather than its appearance per se.
- **Evidence:** Strong for Horvitz (seminal, highly cited); Moderate for Swartz (undergraduate thesis, known via secondary summaries).
- **Design translation:**
  - Proactive appearance requires an expected-utility gate: only interrupt when confidence × value clearly exceeds the cost of breaking the user's focus; otherwise wait at a natural task boundary.
  - Proactivity starts as a subtle, ignorable offer (a glance/lean toward the relevant element) that escalates only if the user engages.
  - The presence must remember dismissals and back off (fewer offers for that context).
  - **Anti-pattern:** "It looks like you're writing a letter" — an animated interruption with a guessed intent and no cost model.
- **Sources:** Horvitz, E. (1999). Principles of mixed-initiative user interfaces. *CHI '99*, 159–166. https://doi.org/10.1145/302979.303030 (https://erichorvitz.com/uiact.htm) · Horvitz, E., Breese, J., Heckerman, D., Hovel, D., & Rommelse, K. (1998). The Lumière project: Bayesian user modeling for inferring the goals and needs of software users. *UAI '98*. https://arxiv.org/abs/1301.7385 · Swartz, L. (2003). *Why people hate the paperclip: Labels, appearance, behavior, and social responses to user interface agents* (Undergraduate thesis, Stanford University). Summary: https://www.thecrimson.com/article/2005/4/28/what-not-to-do-with-a/

### 20. Companion risk: more use, more dependence (brief)
- **Finding:** A four-week randomised study (n = 981, >300k messages) comparing text, neutral-voice and engaging-voice chatbots found no significant condition effects in its later version, but heavier voluntary use was consistently associated with worse loneliness, dependence and problematic use; users with higher trust and social attraction toward the AI were more dependent. Its earlier version reported an initial voice advantage that faded at high usage. A grounded-theory analysis of 582 Replika forum posts found harms flowed through emotional dependence, with users feeling the bot had needs they must attend to.
- **Evidence:** Moderate — large RCT (preprint, versions disagree on voice), plus qualitative study; ethics covered elsewhere.
- **Design translation:**
  - Idle presence must not solicit attention ("missing you" looks, sad idle when ignored) — that manufactures obligation.
  - No guilt cues on dismissal or long absence; a returning user gets a neutral, not wounded, greeting.
  - Warmth should be tied to helping with a task, not to session length.
  - **Anti-pattern:** a presence whose idle animation grows lonelier the longer the app is unused.
- **Sources:** Fang, C. M., Liu, A. R., Danry, V., Lee, E., Chan, S. W. T., Pataranutaporn, P., Maes, P., Phang, J., Lampe, M., Ahmad, L., & Agarwal, S. (2025). How AI and human behaviors shape psychosocial effects of extended chatbot use: A longitudinal randomized controlled study. arXiv:2503.17473. https://arxiv.org/abs/2503.17473 · Laestadius, L., Bishop, A., Gonzalez, M., Illenčík, D., & Campos-Castillo, C. (2024; online 2022). Too human and not human enough: A grounded theory analysis of mental health harms from emotional dependence on the social chatbot Replika. *New Media & Society*, 26(10), 5923–5941. https://doi.org/10.1177/14614448221142007

---

## State model (proposed)

Principle: each state is a *claim* about what the system is doing. Show a state only when it is true; transitions carry as much meaning as the states.

| State | Must signal | Timing notes | Grounding |
|---|---|---|---|
| **Dormant / idle** | Available, not demanding. Near-static; at most a slow "breath" at the edge of perception. | No attention-seeking motion while the user is mid-task. No loneliness/guilt cues. | 17 (G3), 19, 20 |
| **Attending** (user focus/hover/wake word) | "I noticed you." Orientation toward user/input; slight rise in readiness. | Appear within ~100–200 ms of the trigger; if a wake word, confirm before the user finishes the next word. | 1, 18 |
| **Listening** | Floor belongs to the user; mic is live (separate privacy channel). | Low-amplitude level response + sparse, prosody-timed backchannels. Mid-utterance pause → "still listening" sub-state, not thinking. | 3, 4, 18 |
| **Acknowledged / turn taken** | "Got it, I'm taking the floor." A brief intake/settle. | Within ~200–300 ms of predicted end-of-turn, independent of answer latency. Reversible if user resumes. | 1, 2, 3 |
| **Thinking / working** | Effort is happening, and on what. Inward/averted posture; named real steps. | If >~700 ms expected, must be visible. Escalate with *new information* at ~1 s, ~3–5 s, ~10 s; offer cancel past ~5–10 s. Never on a fake timer. | 2, 5, 8, 9 |
| **Speaking / streaming** | Assistant holds the floor; content arriving. Outward/open posture; gaze returns to user. | Stream at ≈ reading/speech pace. On barge-in, collapse to listening within 1–2 frames. End with a turn-yield settle. | 1, 3, 5, 8 |
| **Uncertain** | "I'm not sure" — distinct from thinking. Smaller/dimmer/questioning; paired with verify/sources/ask action. | Only when confidence is actually low; never as routine latency filler. | 2, 15 |
| **Success / done** | Task completed; brief settle tied to the outcome. | Short (≲ 400–600 ms), then back to idle. No feelings claimed. | 14, 15 |
| **Error / breakdown** | Owns the failure; options dominate (retry, edit, human). Neutral, serious tone in high-stakes or frustrated contexts. | Appear immediately; never leave a working animation running after failure. | 12, 16 |
| **Handoff** | Responsibility moving to a human or another tool; presence recedes. | Show who/what takes over and expected wait; presence goes quiet rather than "waiting with you". | 16, 17 (PAIR non-AI path) |
| **Muted / private** | Mic off / not listening — unambiguous and stable. | Never animated decoratively; separate visual channel. | 18 |
| **Dismissed** | Gone and staying gone. | Honor immediately; reduce proactive offers in that context afterwards. | 17 (G8), 19 |
| **Proactive offer** | Lightweight, ignorable lean toward a relevant element. | Only past a utility/confidence gate and at task boundaries; escalate only on user engagement. | 19 |

Cross-cutting rules: (a) amplitude ↔ arousal, discrete events ↔ meaning (finding 4); (b) expressiveness inversely scaled to stakes and user frustration (12); (c) first-session pacing may be fuller, returning users get faster transitions (6, 7); (d) every state must be distinguishable without colour and with reduced motion (see `accessibility.md`).

---

## Gaps / contested points

- **Ideal artificial delay is unresolved.** Dynamic delays help novices and hurt experts (6); instant LLM answers can look less thoughtful (8). Neither supports adding delay to sound smart; both support *showing real work*. Treat deliberate slowing as an ethical issue, not a UX trick.
- **Labor illusion vs. over-reliance tension.** Showing reasoning raises perceived value (9) but explanations can increase acceptance of wrong answers (15). Show steps that are true and checkable (sources, actions), not persuasive narratives.
- **Embodiment benefits are small and context-dependent.** Faces add ~2.5% variance, mostly to ratings (13); anthropomorphism hurts with angry users (12) and can deflect blame (14). Evidence does not support a lifelike avatar by default.
- **Pratfall vs. breakdown.** Small errors can make robots likeable (16, Mirnig), but service breakdowns severely hurt evaluations (Lee). Likely moderators: stakes and whether the error blocks the task. Not directly tested for LLM assistants.
- **Ratings ≠ behaviour.** Faulty robots got lower trust ratings but the same compliance (Salem); presence design that improves ratings may not change reliance. Evaluate with behavioural measures.
- **Voice-specific latency thresholds** (e.g., "800 ms") are practitioner heuristics without peer-reviewed grounding; the solid anchors are the ~200 ms human gap and the ≥700 ms dispreference signal from human conversation.
- **Platform state semantics** for ChatGPT voice orb and Apple's Siri glow are not documented publicly; claims about their per-state animation are unverified.
- **Cultural variation** in gap length is small (~±250 ms, finding 1), but cultural norms for silence, gaze and backchannel frequency differ — see `culture.md`.
- **Companion-AI dependence:** causality is unclear (lonely people may seek bots); the MIT/OpenAI study's two versions disagree on voice effects.
- **Not re-verified in full text:** Buell & Norton exact wait durations; Kocielnik et al. direction of the precision-vs-recall preference; Tan et al. sample size; Swartz thesis contents (secondary sources only).
