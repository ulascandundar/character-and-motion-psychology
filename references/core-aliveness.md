# Core psychology of aliveness and character appeal

## Contents

- **A. Animacy comes from motion**
  - 1. Moving shapes are read as characters with intentions
  - 2. A single dot looks alive when it changes speed and direction while staying aligned with its heading
  - 3. The kinematic cue list: self-propulsion, energy violation, upward motion, accelerate-then-decelerate
  - 4. Goal-directed and efficient paths create the sense of a mind, and facing the user counts as a goal
- **B. Contingency makes something someone**
  - 5. Contingent response beats having a face: faceless blobs earn gaze-following
  - 6. Timely, contingent replies, even from a toy car, build expectations of a relationship
  - 7. Agency is discovered in the pauses: stillness and waiting are part of the loop
  - 8. A humanoid robot lost toddlers when it became predictable, and one contingent giggle was a breakthrough
- **C. Gaze and joint attention**
  - 9. Gaze moves attention reflexively, and eye contact changes processing
  - 10. A robot that looks where *you* look is liked more and seen as more human-like
- **D. Rhythm and synchrony**
  - 11. Moving in time with someone increases liking, but the effect is smaller than the classic study suggests
  - 12. Keepon: a minimal robot with only attention and emotion, given rhythm
- **E. Appearance: cuteness and its limits**
  - 13. Baby schema reliably raises cuteness and caretaking motivation, but it is a static trigger
  - 14. "Kawaii" narrows attention and promotes care, and it can live in motion as well as shape
  - 15. The uncanny valley exists for robot faces, and *mismatch* is the main road into it
- **F. Why people treat machines socially**
  - 16. Minimal social cues trigger "mindless" social rules (CASA / media equation)
  - 17. When people anthropomorphise: available knowledge, the need to predict, and the need for connection (SEEK)
  - 18. Small, harmless mistakes make a robot more likeable (pratfall effect)
- **G. Animation craft applied to robots and agents**
  - 19. Showing forethought before acting and reacting after the outcome makes agents readable and appealing
  - 20. Legible motion exaggerates toward the goal, which is different from predictable motion
  - 21. Idle life: breathing and small "adaptor" motions raise perceived sociability, if they stay subtle
  - 22. Novelty fades: identical reactions habituate, and variation plus memory sustains engagement
- **Gaps / contested points**


Scope: what makes a UI character (mascot, assistant robot, animated icon) or an interface "moment" feel alive, intentional and likeable, according to perception science, developmental psychology, social psychology, HRI and animation practice.

Through-line: people's perception of something as alive is fast and automatic, and it is driven by **how a thing moves and responds**: self-propulsion, changes in speed or direction, goal-directedness, contingent timing, gaze, and rhythm. Static appearance (big eyes, round face) affects liking, but it does not make a character seem alive. Repeated identical reactions decay, while contingent and varied ones hold attention.

Citation status: every source below was checked for title, authors, year and venue via publisher, PMC, DOI or institutional pages in December 2026. Where a detail comes only from press or secondary summaries, this is stated.

---

## A. Animacy comes from motion

### 1. Moving shapes are read as characters with intentions
- **Finding:** In Heider & Simmel's short film, two triangles and a circle move around a box with a "door". Almost every viewer (114 undergraduates in three groups) described the film as a social story with motives, such as chasing, bullying, hiding and rescue, rather than as geometry. No face, body or expression was needed: relative motion and timing were enough.
- **Evidence:** Strong. A classic that has been reproduced endlessly and underpins all later animacy research.
- **Design translation:**
  - Before you add a face, prototype the character as a plain blob. If its *path* does not tell a story (approach, hesitate, retreat, follow), adding eyes will not rescue it.
  - Let the character move *relative to* other UI objects (approaching the card that just updated, shying away from an error toast). Meaning comes from the relationship between objects, not from the object alone.
  - Use doors and thresholds: entering or leaving a container (a dock, a slot, a panel edge) reads strongly as intentional.
  - **Anti-pattern:** a character that only plays canned emotes in place, with no movement relative to anything else on screen.
- **Sources:** Heider, F., & Simmel, M. (1944). An experimental study of apparent behavior. *American Journal of Psychology*, 57(2), 243–259. https://doi.org/10.2307/1416950 (PDF: https://www.cs.uky.edu/~sgware/reading/papers/heider1944experimental.pdf)

### 2. A single dot looks alive when it changes speed and direction while staying aligned with its heading
- **Finding:** Tremoulet & Feldman showed that one rigid object moving on a blank field is rated as alive depending on (a) how much its speed changes, (b) how sharply its direction changes, and (c) whether its long axis stays aligned with its direction of travel. They propose that observers call something animate when its path would be improbable for an inanimate object in that setting. Scholl & Tremoulet's review argues that these impressions are fast, automatic, hard to resist and driven by the stimulus, so they behave more like perception than like reasoning.
- **Evidence:** Strong. Replicated across many paradigms and summarized in later reviews.
- **Design translation:**
  - Animate path changes, not just positions: a brief speed-up *as it turns* reads as "decided to go there", while a constant-velocity tween reads as "being carried".
  - Rotate the character's body to face its direction of travel before or while it moves, so its axis is aligned. A sideways glide looks like a sticker being dragged.
  - Motion that "violates physics" in small ways (starting by itself, slowing without friction, rising against gravity) is exactly the cue that signals life. Use it sparingly and on purpose.
  - **Anti-pattern:** linear or ease-in-out position tweens with a fixed orientation. They are technically smooth but perceptually dead.
- **Sources:** Tremoulet, P. D., & Feldman, J. (2000). Perception of animacy from the motion of a single object. *Perception*, 29(8), 943–951. https://doi.org/10.1068/p3101 · Scholl, B. J., & Tremoulet, P. D. (2000). Perceptual causality and animacy. *Trends in Cognitive Sciences*, 4(8), 299–309. https://doi.org/10.1016/S1364-6613(00)01506-0 (demos: https://perception.yale.edu/Brian/demos/Causality-Basics.html)

### 3. The kinematic cue list: self-propulsion, energy violation, upward motion, accelerate-then-decelerate
- **Finding:** Parovel's 2023 review lists the motion cues that make simple patterns look alive: starting to move with no visible cause (self-propulsion), gaining or holding energy (sudden speed changes, bounces that rise instead of decaying), moving upward against gravity, C- and S-shaped paths, alignment of axis and heading, motion aimed at a goal, and contingent interaction with another object. Newborns already prefer a speed profile that rises and then falls. In "triggering" events, an object leaves *before* it is touched, and that reads as an intentional escape rather than mechanical launching.
- **Evidence:** Strong. A recent peer-reviewed review that synthesizes decades of psychophysics.
- **Design translation:**
  - Give the character a *self-initiated* start: a tiny pre-move (weight shift or lean) before travel, instead of moving only at the instant the user's finger moves it.
  - When something approaches the character (a dragged item, a notification), let it react *before contact*: lean away, look, or hop. Anticipatory avoidance is a strong agency cue.
  - Use a bounce that decays *less* than physics predicts, or a small hop up, to read as "jumping" rather than "falling".
  - **Anti-pattern:** physics-perfect springs everywhere. Pure physics reads as an object, and the life is in the deliberate deviations.
- **Sources:** Parovel, G. (2023). Perceiving animacy from kinematics: visual specification of life-likeness in simple geometric patterns. *Frontiers in Psychology*, 14, 1167809. https://doi.org/10.3389/fpsyg.2023.1167809

### 4. Goal-directed and efficient paths create the sense of a mind, and facing the user counts as a goal
- **Finding:** Twelve-month-olds interpret a moving shape as an agent pursuing a goal, and they expect it to take the *most efficient* route when an obstacle is removed (the teleological or "intentional stance"). Gao, Newman & Scholl found that perceived chasing collapses as the pursuer deviates from heat-seeking: detection falls to chance at about 120° of "chasing subtlety". In the follow-up "wolfpack effect", shapes that merely kept *orienting toward* the user's cursor were perceived as pursuing it and changed how users moved, even though their paths were random.
- **Evidence:** Strong. These are developmental and psychophysical findings, replicated. One alternative explanation of the wolfpack effect (perceived displacement) has been proposed.
- **Design translation:**
  - Pure orientation is cheap agency: a character that keeps its front or eyes *pointed at* the user's finger, cursor or current focus is read as attending, with no other animation needed.
  - When the character travels, take a mostly direct path with small deviations. Too wandering loses the sense of a goal, and perfectly straight loses the sense of life.
  - If the environment changes (a card is removed), take the newly efficient route at once. Taking the old path looks mindless.
  - **Anti-pattern:** idle "wandering" loops with no target. They read as a screensaver, not as a creature.
- **Sources:** Gergely, G., Nádasdy, Z., Csibra, G., & Bíró, S. (1995). Taking the intentional stance at 12 months of age. *Cognition*, 56(2), 165–193. https://doi.org/10.1016/0010-0277(95)00661-H (record: https://research.ceu.edu/en/publications/taking-the-intentional-stance-at-12-months-of-age/) · Gao, T., Newman, G. E., & Scholl, B. J. (2009). The psychophysics of chasing: A case study in the perception of animacy. *Cognitive Psychology*, 59(2), 154–179. https://doi.org/10.1016/j.cogpsych.2009.03.001 (PDF: https://taogao.comm.ucla.edu/static/pdf/The%20psychophysics%20of%20chasing_Gao%20Newman%20Scholl_2009.pdf) · Gao, T., McCarthy, G., & Scholl, B. J. (2010). The wolfpack effect. *Psychological Science*, 21(12), 1845–1853. https://doi.org/10.1177/0956797610388814 (PDF: https://taogao.comm.ucla.edu/static/pdf/The%20wolfpack%20effect_Gao%20McCarthy%20Scholl_2010.pdf; demo: https://perception.yale.edu/Brian/demos/Animacy-Wolfpack.html)

---

## B. Contingency makes something someone

### 5. Contingent response beats having a face: faceless blobs earn gaze-following
- **Finding:** Eighty-three 12-month-olds watched a faceless furry object for one minute, after which it turned 45° to one side. Infants followed its "gaze" in every condition *except* the one where the object had neither a face nor contingent, interactive behaviour. Contingency alone, without a face, was enough. Movellan & Watson replicated the idea with a non-humanoid robot: 28 ten-month-olds interacted with it for 3 minutes, and those who met the version with human-like contingency structure began following its "line of regard".
- **Evidence:** Strong/Moderate. A classic developmental finding, with a robot replication as a technical report.
- **Design translation:**
  - Invest in *responding to the user* before you invest in facial detail: a character that beeps back, turns, or shifts when touched or spoken to will be treated as an agent.
  - Once the character has been contingent, its *orientation becomes a pointer*: users will follow where it turns. Use that to guide attention to the relevant card or field.
  - **Anti-pattern:** a richly modelled face that does not react to anything the user does. Appearance without contingency does not earn social status.
- **Sources:** Johnson, S., Slaughter, V., & Carey, S. (1998). Whose gaze will infants follow? The elicitation of gaze-following in 12-month-olds. *Developmental Science*, 1(2), 233–238. https://doi.org/10.1111/1467-7687.00036 · Movellan, J. R., & Watson, J. S. (2002). The development of gaze following as a Bayesian systems identification problem. UCSD MPLab TR 2002.01. https://inc.ucsd.edu/mplab/68/media/mplab2002.01.pdf

### 6. Timely, contingent replies, even from a toy car, build expectations of a relationship
- **Finding:** More than 60 infants aged 7–8 months played in a room with a remote-controlled car or an unfamiliar adult. The car "answered" their babbling either contingently or at random. Infants with the *contingent* car formed strong expectations that it would keep interacting. When responses were stopped for 2 minutes after 10 minutes of play, these infants showed the largest "extinction burst" of vocalising, aimed at the car rather than at their caregiver. The effect was stronger for the contingent car than for the human stranger.
- **Evidence:** Moderate. One peer-reviewed study in *Infancy* (2024); details here come from the lab's and the university's releases.
- **Design translation:**
  - What builds a bond is *timing relative to the user's act*, not the content of the reply: respond within a natural conversational beat (a few hundred milliseconds) to taps, drags and voice.
  - A random or decorative idle reaction teaches nothing. Every expressive beat should be tied to a user action or a real state change.
  - The extinction burst suggests that once users expect contingency, *silence becomes a signal*. If the character must stop responding (loading, offline), show *why* (sleeping, waiting) so the silence is not read as rejection.
  - **Anti-pattern:** reactions on a timer ("wave every 8 s"). They are equivalent to the random-response car, which formed no relationship.
- **Sources:** Venditti, J. A., et al. (2024). Contingency enables the formation of social expectations about an artificial agent. *Infancy*. https://doi.org/10.1111/infa.12614 · Cornell Chronicle summary: https://news.cornell.edu/node/329109 · Lab note: https://lifespanlabs.cornell.edu/news/new-b-a-b-y-lab-paper-shows-that-contingency-enables-learning-from-an-artificial-agent

### 7. Agency is discovered in the pauses: stillness and waiting are part of the loop
- **Finding:** Infants aged 3–4 months had a foot tethered to a mobile and were tracked with 3D motion capture. They discovered that they controlled the mobile through a sudden "aha" rise in kick rate. They also often *paused*, waiting for the mobile to stop before kicking again, and the authors argue these stillness periods are central to detecting one's own causal power. After untethering, infants kept kicking at peak rate, which suggests they expected a response.
- **Evidence:** Moderate. One PNAS study (n = 16) with dynamical modelling.
- **Design translation:**
  - Design the character's response so it *ends clearly* and the user can see the cause and effect: act, react, settle, wait. A response that never settles (endless jiggle) hides the user's agency.
  - Give the character its own "waiting" pose after it reacts, a visible readiness that invites the next action (turn-taking).
  - **Anti-pattern:** constant motion that covers up causality. If the character is always moving, the user cannot tell which movements they caused.
- **Sources:** Sloan, A. T., Jones, N. A., & Kelso, J. A. S. (2023). Meaning from movement and stillness: Signatures of coordination dynamics reveal infant agency. *PNAS*, 120(39), e2306732120. https://doi.org/10.1073/pnas.2306732120 (earlier preprint, "On the emergence of agency": https://arxiv.org/abs/2212.03123)

### 8. A humanoid robot lost toddlers when it became predictable, and one contingent giggle was a breakthrough
- **Finding:** The QRIO robot spent 45 sessions over 5 months in a classroom of 18–24-month-olds. Interaction quality rose during Phase I, *collapsed* in Phase II when the robot ran predictable behaviour (mainly dancing, with the same song repeated many times; choreographed and optic-flow dancing did not differ), and recovered in Phase III when its full interactive repertoire returned. A simple contingency, giggling when touched on the head, had an outsized effect. Over time children's touch toward the robot came to resemble their touch toward peers, and they covered it with a blanket at the end of sessions and helped it up after falls.
- **Evidence:** Moderate–Strong. A long field study in PNAS, single site.
- **Design translation:**
  - Hand-authored "show" animations, however polished, do not sustain engagement. Responsiveness does.
  - Find the character's "head-pat giggle": one small, reliable, *touch-contingent* reaction that users can find and repeat.
  - Letting the character be helped (it tips over and the user can set it upright, it gets "cold" and can be tucked in) invites caretaking, which is a deeper bond than amusement.
  - **Anti-pattern:** a looped celebratory dance as the main "personality" feature.
- **Sources:** Tanaka, F., Cicourel, A., & Movellan, J. R. (2007). Socialization between toddlers and robots at an early childhood education center. *PNAS*, 104(46), 17954–17958. https://doi.org/10.1073/pnas.0707769104 (PMC: https://pmc.ncbi.nlm.nih.gov/articles/PMC2084278)

---

## C. Gaze and joint attention

### 9. Gaze moves attention reflexively, and eye contact changes processing
- **Finding:** Even schematic line-drawn eyes looking left or right shift observers' attention in that direction *automatically*, even when gaze does not predict where the target will appear (Friesen & Kingstone, 1998). Later work found that non-predictive arrows can also cue attention, so gaze is powerful but not unique. Perceived eye contact ("eye contact effect") modulates the processing that follows and engages the social-brain network, and infants prefer direct gaze from birth.
- **Evidence:** Strong. Heavily replicated cueing paradigm and a major review.
- **Design translation:**
  - A character's glance is a pointer you cannot fully switch off: never let it look somewhere irrelevant while the user needs to focus elsewhere, because it will pull attention.
  - Use the sequence *look at user → look at target → look back at user* to hand off attention ("this one"). It is the minimal joint-attention move.
  - Reserve direct eye contact for moments of address (greeting, question, confirmation). Constant staring wastes the signal and can feel intrusive.
  - **Anti-pattern:** eyes that wander decoratively (random saccades) during a task. They create involuntary distraction.
- **Sources:** Friesen, C. K., & Kingstone, A. (1998). The eyes have it! Reflexive orienting is triggered by nonpredictive gaze. *Psychonomic Bulletin & Review*, 5(3), 490–495. https://doi.org/10.3758/BF03208827 · Senju, A., & Johnson, M. H. (2009). The eye contact effect: mechanisms and development. *Trends in Cognitive Sciences*, 13(3), 127–134. https://doi.org/10.1016/j.tics.2008.11.009 (accepted MS: https://eprints.bbk.ac.uk/id/eprint/4673)

### 10. A robot that looks where *you* look is liked more and seen as more human-like
- **Finding:** Thirty-two participants chose objects while an iCub robot face either followed their choice with its gaze on 80% of trials ("joint") or looked at the other object on 80% of trials ("disjoint"). The gaze-following robot was rated more human-like (median 15 vs 13, p = .001) and slightly more likeable (p = .046, one-tailed), and more participants preferred it (15 vs 4, 13 no preference). Gaze-following did *not* change how strongly its own gaze cued participants' attention.
- **Evidence:** Moderate. Small sample. The likeability effect is borderline and hedged by the authors, while the human-likeness effect is clearer.
- **Design translation:**
  - The character should attend to *the user's focus*, not only to the user: track the element under the finger, the field being typed in, or the item just selected.
  - Following the user's attention is responsive. Leading it should be reserved for real guidance. Too much leading feels bossy.
  - **Anti-pattern:** a character that always looks at the camera or user regardless of what they are doing. It looks fixed, not attentive.
- **Sources:** Willemse, C., Marchesi, S., & Wykowska, A. (2018). Robot faces that follow gaze facilitate attentional engagement and increase their likeability. *Frontiers in Psychology*, 9, 70. https://doi.org/10.3389/fpsyg.2018.00070 · Related: Willemse, C., & Wykowska, A. (2019). In natural interaction with embodied robots, we prefer it when they follow our gaze. *Phil. Trans. R. Soc. B*, 374. https://pmc.ncbi.nlm.nih.gov/articles/PMC6452241

---

## D. Rhythm and synchrony

### 11. Moving in time with someone increases liking, but the effect is smaller than the classic study suggests
- **Finding:** In Hove & Risen's study, participants who tapped in synchrony with an experimenter later liked that experimenter more, and the effect depended on *timing* rather than on matching movement form. Meta-analysis (Mogan, Fischer & Bulbulia, 2017; 60 experiments) found small-to-medium effects of synchrony on perceived bonding and medium effects on prosocial behaviour. However, analyses restricted to experimenter-blind studies found the prosocial effect indistinguishable from zero, and expectancy effects may inflate the literature.
- **Evidence:** Contested. The direction is consistent, but the size is uncertain and partly inflated by expectancy effects.
- **Design translation:**
  - Use synchrony as an *easter egg or bonding beat*, not as a core mechanic: the character briefly matches the tempo of the user's repeated taps, scrolling rhythm or voice cadence.
  - Lock onto the user's tempo, not onto a fixed beat. The research effect concerns *interpersonal* timing, so matching the user is what counts.
  - **Anti-pattern:** a character bobbing to its own fixed tempo regardless of the user. That is decoration, not synchrony.
- **Sources:** Hove, M. J., & Risen, J. L. (2009). It's all in the timing: Interpersonal synchrony increases affiliation. *Social Cognition*, 27(6), 949–960. https://doi.org/10.1521/soco.2009.27.6.949 · Mogan, R., Fischer, R., & Bulbulia, J. A. (2017). To be in synchrony or not? A meta-analysis of synchrony's effects on behavior, perception, cognition and affect. *Journal of Experimental Social Psychology*, 72. https://doi.org/10.1016/j.jesp.2017.03.009 · Expectancy critique: "Expectancy effects threaten the inferential validity of synchrony-prosociality research" (2023): https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9987344/

### 12. Keepon: a minimal robot with only attention and emotion, given rhythm
- **Finding:** Keepon is a small yellow "snowman" with two eyes (cameras), a nose (microphone) and four degrees of freedom. It was designed to express only *attention* (where it looks) and *emotion* (rocking, bobbing). Children, including autistic children, engaged with it through progressively richer play. When Keepon synchronised its dancing to music, children's involvement changed. In leader/follower studies, children who followed the robot matched its movement and tracked the beat more closely.
- **Evidence:** Moderate. Several peer-reviewed HRI studies with small samples, plus a long programme of field work.
- **Design translation:**
  - Two channels are enough: *where it attends* and *how it bounces*. Before you add features, ask whether these two are fully used.
  - Let the user lead sometimes and the character lead sometimes. Swapping roles keeps rhythmic play alive.
  - Squash and bob on a soft body reads as emotion without needing a facial expression change.
  - **Anti-pattern:** solving "it needs more personality" by adding limbs, props or facial features instead of richer attention and rhythm.
- **Sources:** Kozima, H., Michalowski, M. P., & Nakagawa, C. (2009). Keepon: A playful robot for research, therapy, and entertainment. *International Journal of Social Robotics*, 1(1), 3–18. https://doi.org/10.1007/s12369-008-0009-8 · Michalowski, M. P., Sabanovic, S., & Kozima, H. (2007). A dancing robot for rhythmic social interaction. *HRI '07*, 89–96. https://doi.org/10.1145/1228716.1228729 · Kozima & Michalowski (2007), Rhythmic synchrony for attractive human-robot interaction: https://www.ri.cmu.edu/publications/rhythmic-synchrony-for-attractive-human-robot-interaction · Michalowski, Simmons & Kozima (2009), Rhythmic attention in child-robot dance play (RO-MAN): https://doi.org/10.1109/ROMAN.2009.5326143

---

## E. Appearance: cuteness and its limits

### 13. Baby schema reliably raises cuteness and caretaking motivation, but it is a static trigger
- **Finding:** Lorenz proposed that infant features (large head, high forehead, big eyes, round face) trigger caretaking. Glocker et al. manipulated real infant photos parametrically. High baby-schema faces were rated cuter and evoked more motivation to give care than unmanipulated or low baby-schema faces. A companion fMRI study linked baby schema to the brain's reward system (nucleus accumbens).
- **Evidence:** Strong for the effect on liking and care motivation. It does not show that baby schema creates *aliveness* or sustained engagement.
- **Design translation:**
  - Use baby-schema proportions to set an *approachable baseline* (head-heavy, round, low-set features). After that, spend your effort on behaviour.
  - Cuteness invites *care*, so design things the user can care for (help it, wait for it, tuck it in). That links the static trigger to a behavioural loop.
  - **Anti-pattern:** making the eyes bigger or "happier" to fix a character that feels lifeless. That increases cuteness, not life, and users read it as cosmetic.
- **Sources:** Lorenz, K. (1943). Die angeborenen Formen möglicher Erfahrung. *Zeitschrift für Tierpsychologie*, 5(2), 235–409. · Glocker, M. L., Langleben, D. D., Ruparel, K., Loughead, J. W., Gur, R. C., & Sachser, N. (2009). Baby schema in infant faces induces cuteness perception and motivation for caretaking in adults. *Ethology*, 115(3), 257–263. https://doi.org/10.1111/j.1439-0310.2008.01603.x (PMC: https://pmc.ncbi.nlm.nih.gov/articles/PMC3260535) · Glocker et al. (2009). Baby schema modulates the brain reward system in nulliparous women. *PNAS*, 106(22), 9115–9119. (PDF: https://www.cceb.upenn.edu/csa/assets/user-content/documents/PNAS-2009-Glocker.pdf)

### 14. "Kawaii" narrows attention and promotes care, and it can live in motion as well as shape
- **Finding:** Across three experiments, viewing baby-animal images (versus adult animals) improved accuracy on a fine-motor dexterity task and on visual search, and it reduced the global-precedence bias. Pleasant food images had no such effect, so cuteness specifically narrows attention and increases carefulness. Nittono's two-layer model treats kawaii as a positive emotion tied to social approach (wanting to stay near and watch). Separately, Roomba studies found that some *motions* are judged kawaii, with jerk (change in acceleration) a contributing but not sufficient factor.
- **Evidence:** Moderate. PLOS ONE (three experiments) and a theory paper. The motion studies are small engineering-conference work.
- **Design translation:**
  - Cute moments suit *careful* tasks (form review, confirming a payment) because they support focus. They should not be used as distraction or a reward slot.
  - Express cuteness through motion quality: small, quick, slightly "toddler-like" corrections (a little stumble-and-catch, a hesitant start) can read cute without changing the art.
  - **Anti-pattern:** cute bursts (hearts, sparkles) at high-stakes moments where they trivialise the action. Cuteness should support approach and care, not dilute seriousness.
- **Sources:** Nittono, H., Fukushima, M., Yano, A., & Moriya, H. (2012). The power of kawaii: Viewing cute images promotes a careful behavior and narrows attentional focus. *PLOS ONE*, 7(9), e46362. https://doi.org/10.1371/journal.pone.0046362 · Nittono, H. (2016). The two-layer model of "kawaii": A behavioural science framework for understanding kawaii and cuteness. *East Asian Journal of Popular Culture*, 2(1), 79–95. https://doi.org/10.1386/eapc.2.1.79_1 · Sugano, S., Miyaji, Y., & Tomiyama, K. (2013). Study of kawaii-ness in motion: physical properties of kawaii motion of Roomba. *HCII 2013*, LNCS 8004, 620–629. https://doi.org/10.1007/978-3-642-39232-0_67

### 15. The uncanny valley exists for robot faces, and *mismatch* is the main road into it
- **Finding:** Mori (1970) proposed that affinity rises with human-likeness and then drops sharply just short of full realism, and that movement amplifies this. Mathur & Reichling rated 80 real robot faces and found a valley in explicit likability, with weaker effects on trust. Kätsyri et al.'s review found no consistent support for the naive version or for movement amplifying it, but good support for *perceptual mismatch*: realism that is inconsistent across features, such as human eyes on a cartoon face or human-like motion on a toy body. Mori himself advised building non-human-looking robots rather than trying to cross the valley.
- **Evidence:** Contested in shape but Strong for mismatch. The overall curve depends on conditions.
- **Design translation:**
  - Choose one level of stylisation and keep *every* channel at it: shape, texture, eye rendering, motion fidelity and voice.
  - Do not give a simple geometric character photorealistic eyes or motion-captured human micro-movements. Stylised characters need stylised (animated, exaggerated) motion.
  - Prefer clearly non-human, abstract or creature-like designs for an assistant. They avoid the valley and avoid overpromising human competence.
  - **Anti-pattern:** a "realistic" 3D humanoid assistant face with lip-sync that is almost right.
- **Sources:** Mori, M. (1970/2012). The uncanny valley (K. F. MacDorman & N. Kageki, Trans.). *IEEE Robotics & Automation Magazine*, 19(2), 98–100. https://ieeexplore.ieee.org/document/6213238 (open text: https://spectrum.ieee.org/the-uncanny-valley) · Mathur, M. B., & Reichling, D. B. (2016). Navigating a social world with robot partners: A quantitative cartography of the Uncanny Valley. *Cognition*, 146, 22–32. https://doi.org/10.1016/j.cognition.2015.09.008 · Kätsyri, J., Förger, K., Mäkäräinen, M., & Takala, T. (2015). A review of empirical evidence on different uncanny valley hypotheses. *Frontiers in Psychology*, 6, 390. https://doi.org/10.3389/fpsyg.2015.00390

---

## F. Why people treat machines socially

### 16. Minimal social cues trigger "mindless" social rules (CASA / media equation)
- **Finding:** Across many experiments, people applied politeness norms, reciprocity, gender stereotypes and in-group favouritism to computers, even though they explicitly stated that computers lack feelings. Nass & Moon attribute this to *mindless* rule-following triggered by cues such as voice, interactivity and filling a social role, not to deliberate anthropomorphism.
- **Evidence:** Strong (classic programme). Some effects are weaker in modern replications with tech-savvy users, but the core holds.
- **Design translation:**
  - You do not need a face to be social. Turn-taking, a voice, and remembering what the user did already trigger social rules, so design the character's *manners* (greeting, thanks, apology, not interrupting) deliberately.
  - Reciprocity works both ways: a character that helps first earns more patience later. One that asks first (permissions, ratings) spends goodwill.
  - **Anti-pattern:** a cute character that behaves rudely: it interrupts, praises itself, or nags. Users apply human judgement to its manners.
- **Sources:** Nass, C., & Moon, Y. (2000). Machines and mindlessness: Social responses to computers. *Journal of Social Issues*, 56(1), 81–103. https://doi.org/10.1111/0022-4537.00153 · Reeves, B., & Nass, C. (1996). *The Media Equation: How People Treat Computers, Television, and New Media Like Real People and Places*. CSLI Publications / Cambridge University Press.

### 17. When people anthropomorphise: available knowledge, the need to predict, and the need for connection (SEEK)
- **Finding:** Epley, Waytz & Cacioppo's three-factor theory says anthropomorphism rises with (1) how easily human-like knowledge comes to mind (elicited agent knowledge), (2) **effectance motivation**, the need to understand and predict an agent, and (3) **sociality motivation**, the need for social connection (lonely people anthropomorphise more). Waytz et al. (2010, five studies) showed that making a non-human agent *less predictable* increased the mind attributed to it.
- **Evidence:** Strong. An influential theory with multiple experimental confirmations.
- **Design translation:**
  - A small, *bounded* unpredictability (varied timing or choice among equivalent reactions) increases perceived mind. Unpredictability in *function* (did it save?) only increases frustration.
  - Users who are stressed or alone (night-time use, waiting for results) will anthropomorphise more. Be gentle and do not exploit this (see `ethics.md`).
  - **Anti-pattern:** fully deterministic, identical reactions, which read as a mechanism, or randomness in task outcomes, which is untrustworthy. Vary the *expression*, never the *result*.
- **Sources:** Epley, N., Waytz, A., & Cacioppo, J. T. (2007). On seeing human: A three-factor theory of anthropomorphism. *Psychological Review*, 114(4), 864–886. https://doi.org/10.1037/0033-295X.114.4.864 · Waytz, A., Morewedge, C. K., Epley, N., Monteleone, G., Gao, J.-H., & Cacioppo, J. T. (2010). Making sense by making sentient: Effectance motivation increases anthropomorphism. *JPSP*, 99(3), 410–435. https://doi.org/10.1037/a0020240 (PDF: https://static1.squarespace.com/static/51e3f4ede4b053e5f0062efd/t/51f7e1c7e4b06892daa73fe5/1375199687213/making-sense-by-making-sentient.pdf)

### 18. Small, harmless mistakes make a robot more likeable (pratfall effect)
- **Finding:** In Aronson's original study, a *highly competent* person who spilled coffee became more liked, while an average person who did the same became less liked. Mirnig et al. had a NAO robot make scripted errors (social-norm violations and technical glitches) with 45 participants. The faulty robot was rated more likeable (M 4.30 vs 3.93, p = .044, r = .30), and perceived intelligence and anthropomorphism did not drop.
- **Evidence:** Moderate. The original is classic but small; the robot study is a single small study with errors unrelated to the task. Mettee & Wilkins (1972) found that the severity of the blunder matters.
- **Design translation:**
  - Let the character have *harmless, physical* clumsiness that it recovers from (bumps the edge, wobbles, catches itself). Never let it make errors in the *task*.
  - The effect needs established competence first: the character must be reliably useful before small flaws make it endearing.
  - When the system really fails, a short self-aware recovery from the character (a sheepish look, then the fix) can humanise it, but only paired with a real recovery path.
  - **Anti-pattern:** comedic failure in money, data or deadline flows. In those flows a pratfall reads as incompetence.
- **Sources:** Aronson, E., Willerman, B., & Floyd, J. (1966). The effect of a pratfall on increasing interpersonal attractiveness. *Psychonomic Science*, 4(6), 227–228. https://doi.org/10.3758/BF03342263 · Mirnig, N., Stollnberger, G., Miksch, M., Stadler, S., Giuliani, M., & Tscheligi, M. (2017). To err is robot: How humans assess and act toward an erroneous social robot. *Frontiers in Robotics and AI*, 4, 21. https://doi.org/10.3389/frobt.2017.00021

---

## G. Animation craft applied to robots and agents

### 19. Showing forethought before acting and reacting after the outcome makes agents readable and appealing
- **Finding:** Takayama, a Pixar animator (Dooley) and Ju applied *anticipation* and *reaction* to a PR2 robot: it looked at or considered the target before acting, and expressed a response to success or failure afterwards. In an online video study (N = 273, 2×2 between-subjects design), forethought and goal-oriented reactions both improved how people perceived the robot (appeal and readability of its intentions). Ribeiro & Paiva adapted Disney's principles to the EMYS robot head, and people understood its emotions better. Hoffman & Ju argue that robots should be *designed around their expressive movement* from the start, using animation sketches and movement prototypes.
- **Evidence:** Moderate. Peer-reviewed HRI studies plus 70+ years of practitioner principles (Thomas & Johnston; Lasseter). The per-measure attribution for Takayama comes partly from secondary summaries, so check the PDF before quoting numbers.
- **Design translation:**
  - Before any action the assistant takes (opening a result, filling a form), add a 150–400 ms "forethought" beat: glance at the target, slight lean, then act. This is the cheapest way to make AI actions feel *intended* rather than sudden.
  - After the outcome, *react to the outcome*, not generically: a small satisfied settle on success, a brief "hm" and redirect on failure. Reactions must differ by result.
  - Treat the 12 principles (anticipation, follow-through, slow-in/slow-out, arcs, secondary action, timing, exaggeration, appeal) as tools for *readability*, not for decoration.
  - **Anti-pattern:** the same "success bounce" for every outcome, or an action that fires with no lead-in. Both remove the sense of thought.
- **Sources:** Takayama, L., Dooley, D., & Ju, W. (2011). Expressing thought: Improving robot readability with animation principles. *HRI '11*, 69–76. https://doi.org/10.1145/1957656.1957674 (PDF: https://www.wendyju.com/publications/151r-takayama.pdf) · Ribeiro, T., & Paiva, A. (2012). The illusion of robotic life: principles and practices of animation for robots. *HRI '12*, 383–390. https://doi.org/10.1145/2157689.2157814 · Hoffman, G., & Ju, W. (2014). Designing robots with movement in mind. *Journal of Human-Robot Interaction*, 3(1). https://doi.org/10.5898/JHRI.3.1.Hoffman · Thomas, F., & Johnston, O. (1981). *The Illusion of Life: Disney Animation*. Abbeville Press. · Lasseter, J. (1987). Principles of traditional animation applied to 3D computer animation. *SIGGRAPH '87*. https://doi.org/10.1145/37402.37407

### 20. Legible motion exaggerates toward the goal, which is different from predictable motion
- **Finding:** Dragan, Lee & Srinivasa formalise two different properties. *Predictable* motion matches what an observer expects given a known goal. *Legible* motion lets an observer *infer* the goal early. The two can conflict: legible trajectories often exaggerate away from competing goals so intent becomes clear sooner, and experiments confirmed this. Too much exaggeration becomes surprising, so a "trust region" limits it.
- **Evidence:** Strong. A formal model plus user studies, widely built upon in HRI.
- **Design translation:**
  - When the character moves toward one of several similar targets (cards in a list), arc *away from the neighbours* early so the user knows which one it means before it arrives.
  - Use exaggeration to show *where it's going*, not just *that it's happy*.
  - **Anti-pattern:** a straight-line move between adjacent targets, where users cannot tell which card the assistant "chose" until it lands.
- **Sources:** Dragan, A. D., Lee, K. C. T., & Srinivasa, S. S. (2013). Legibility and predictability of robot motion. *HRI '13*, 301–308. https://doi.org/10.1109/HRI.2013.6483603 (PDF: https://web.archive.org/web/20220624015643/https://personalrobotics.cs.washington.edu/publications/dragan2013legible.pdf)

### 21. Idle life: breathing and small "adaptor" motions raise perceived sociability, if they stay subtle
- **Finding:** Adding a breathing motion to a collaborative robot arm improved most perception measures, and gaze cues alone raised likeability and perceived sociability (Terzioglu, Mutlu & Şahin, HRI 2020). In a study with 20 five-year-olds, a robot that made small self-directed "adaptor" movements during idle moments was rated more human and friendly than one that only tracked faces. The effect grew with movement intensity, and at the tested levels the movements did not disrupt the task.
- **Evidence:** Moderate. Small HRI studies with consistent direction.
- **Design translation:**
  - Give the idle state a slow, low-amplitude "breath" (scale or vertical bob at roughly a resting breathing rate) so the character never fully freezes. Freezing reads as crashed.
  - Add occasional *self-directed* micro-actions (adjusting posture, a glance around, settling) at irregular intervals. Self-directed movement signals an inner state.
  - Tie idle intensity to context: calmer while the user is reading or typing, more alert when the user pauses or returns.
  - **Anti-pattern:** a constant, metronomic bob that competes with content. Idle life must be the lowest-energy layer on the screen and must respect reduced-motion settings.
- **Sources:** Terzioglu, Y., Mutlu, B., & Şahin, E. (2020). Designing social cues for collaborative robots: The role of gaze and breathing in human-robot collaboration. *HRI '20*, 343–357. https://doi.org/10.1145/3319502.3374829 · Asselborn, T., Johal, W., & Dillenbourg, P. (2017). Keep on moving! Exploring anthropomorphic effects of motion during idle moments. *RO-MAN 2017*, 897–902. https://doi.org/10.1109/ROMAN.2017.8172409

### 22. Novelty fades: identical reactions habituate, and variation plus memory sustains engagement
- **Finding:** Long-term HRI studies repeatedly report a novelty effect: early excitement decays over days to weeks (Leite, Martinho & Paiva's survey; Kanda et al.'s elementary-school field trial; Fernaeus et al.'s months-long Pleo home study). The drop in children's interaction with QRIO when it became repetitive (finding 8) is a direct demonstration. Anki designed Cozmo with feature-film animators and an "emotion engine" that combines head, lift, eye and sound layers procedurally, with internal states (for example confidence and bravery) shifted by events. The aim was that it would rarely react the same way twice.
- **Evidence:** Strong for the novelty decay (many long-term studies). Practitioner evidence for the Cozmo approach (industry design, press accounts, no published evaluation).
- **Design translation:**
  - Author each reaction as a *family* of 3–6 variants (different timing, amplitude, secondary action) and choose among them with recency avoidance. Never replay the exact same clip twice in a row.
  - Drive variation from *state*, not dice: a character that has helped the user many times might greet them more warmly. Memory-based change reads as relationship, while random change reads as noise.
  - Let rare reactions remain rare (a reaction that shows once a week, or only after a streak). Scarcity protects them from habituation.
  - **Anti-pattern:** a single "delight" animation on every success, which becomes invisible or irritating within days.
- **Sources:** Leite, I., Martinho, C., & Paiva, A. (2013). Social robots for long-term interaction: A survey. *International Journal of Social Robotics*, 5(2), 291–308. https://doi.org/10.1007/s12369-013-0178-y · Kanda, T., Hirano, T., Eaton, D., & Ishiguro, H. (2004). Interactive robots as social partners and peer tutors for children: A field trial. *Human-Computer Interaction*, 19(1–2), 61–84. https://doi.org/10.1207/s15327051hci1901&2_4 · Fernaeus, Y., Håkansson, M., Jacobsson, M., & Ljungblad, S. (2010). How do you play with a robotic toy animal? A long-term study of Pleo. *IDC '10*, 39–48. https://doi.org/10.1145/1810543.1810549 · Cozmo design (practitioner): Design News, "From Cozmo to Vector: How Anki designs robots with emotional intelligence" https://www.designnews.com/testing-measurement/from-cozmo-to-vector-how-anki-designs-robots-with-emotional-intelligence · The Robot Report, "Cozmo AI robot brings Wall-E to life" https://www.therobotreport.com/cozmo-ai-robot-brings-wall-e-to-life/ · Breazeal, C. (2003). Emotion and sociable humanoid robots. *Int. J. Human-Computer Studies*, 59(1–2), 119–155. https://doi.org/10.1016/S1071-5819(03)00018-1 (motivational and emotional state architecture behind expression, Kismet)

---

## Gaps / contested points

- **Synchrony size is uncertain.** The direction is consistent, but blinded analyses shrink prosocial effects to about zero, and expectancy effects may inflate the literature. Treat rhythm-matching as a delight layer, not a core engagement driver.
- **Uncanny valley shape is not settled.** Only the *mismatch* account is well supported, and movement amplifying the valley is not consistently supported. The robust advice is to be consistent in stylisation, not to aim for "X% human-like".
- **Pratfall evidence for robots is thin:** one small study with errors unrelated to the task. Severity and domain (money, health) almost certainly reverse the effect. No study tests pratfalls for *AI-assistant* errors in real tasks.
- **Unpredictability tension.** Waytz et al. (more mind with unpredictability) and Dragan et al. (legibility and predictability for collaboration) pull in opposite directions. The reconciliation proposed here (vary the expression, never the outcome or the path to the goal) is a design synthesis, not a tested result.
- **Infant findings applied to adults.** Contingency and gaze findings (Johnson 1998, Cornell 2024, Kelso 2023) come from infants. Adult evidence comes mainly from HRI studies with small samples. The mechanism probably carries over, but effect sizes for adults using a phone UI are unknown.
- **Screen vs embodied.** Most HRI findings use physical robots or a robot face on a screen. Embodiment typically strengthens social effects, so 2D/3D on-screen characters may get weaker versions.
- **Cuteness → focus (Nittono 2012)** used passive image viewing before a task. Whether a cute *animated character during* the task improves or harms focus has not been tested and could plausibly go either way (distraction).
- **Takayama et al. 2011:** the PDF could not be text-extracted during research. The direction of effects (forethought and reaction improve perception and appeal) is confirmed by secondary summaries, but check per-measure numbers before quoting.
- **Cozmo's "emotion engine"** has no peer-reviewed evaluation. Its claims come from company statements and press.
- **Covered in other files:** (`culture.md`, `accessibility.md`, `ethics.md`) cultural differences in how cuteness and eye-region expression are read, accessibility (vestibular sensitivity, reduced motion, neurodivergent preference for predictability, which the Cornell lab also flags for autism), and ethics of exploiting sociality motivation in lonely users.
