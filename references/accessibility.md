# Accessibility and neurodiversity

## Contents

  - C1. Idle and ambient character loops must be pausable (WCAG 2.2.2, Level A)
  - C2. Flashing: the three-flashes rule and photosensitive epilepsy
  - C3. Vestibular sensitivity is common, and specific motion types trigger it
  - C4. Reduced motion means "reduce or replace", not "delete the character"
  - C5. Animated peripherals capture attention and hurt reading; worse for attention-sensitive users
  - C6. Characters give only a small boost to understanding; design for cognitive load
  - C7. Autistic users: predictability over surprise
  - C8. Screen-reader users need the character's *state*, not its animation
  - C9. Older adults: slower processing, more balance issues, less taste for cuteness
  - Accessibility checklist
- **Gaps / contested points**


Scope: animated characters and emotional moments for users with vestibular sensitivity, photosensitivity, attention differences, autism, screen readers, and older users.

Evidence labels: **Strong** (replicated / meta-analytic / large-sample peer-reviewed), **Moderate** (single peer-reviewed study or small samples), **Practitioner** (platform guidelines, industry data, journalism), **Regulatory** (law, regulator guidance, enforcement), **Contested** (credible disagreement in the literature). Sources were checked for existence in December 2026; where only an abstract or secondary summary was reachable, the finding says so. All text is paraphrased.

---

### C1. Idle and ambient character loops must be pausable (WCAG 2.2.2, Level A)
- **Finding:** Content that moves, blinks or scrolls, starts automatically, lasts more than 5 seconds and sits alongside other content needs a way to pause, stop or hide it, unless the motion is essential. Brief attention-drawing blinks are acceptable if they stop within 5 seconds. W3C notes people with attention deficits are especially distracted by blinking, along with some people with cognitive, reading or intellectual disabilities.
- **Evidence:** Regulatory (WCAG is referenced by EU EN 301 549, US Section 508, etc.).
- **Design translation:**
  - A character's idle loop (breathing, floating, blinking) either stops/settles within 5 s or has an off switch (settings + respects reduced motion).
  - Prefer event-driven aliveness (reacts, then rests) over perpetual motion; this is also better psychology.
  - Attention cues (a wave toward a new feature) play once, under 5 s, and never loop.
  - **Anti-pattern:** a mascot that bobs continuously next to a form field the user is reading.
- **Sources:**
  - W3C. Understanding SC 2.2.2: Pause, Stop, Hide (WCAG 2.2). https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html

### C2. Flashing: the three-flashes rule and photosensitive epilepsy
- **Finding:** WCAG 2.3.1 (Level A) forbids content flashing more than 3 times in any one-second period unless below the general and red flash thresholds (combined flashing area under ~25% of a 10° visual field, ~341×256 px at 1024×768). Saturated red transitions are treated separately because people are more sensitive to them. Photosensitive epilepsy affects about 3% of people with epilepsy (~1 in 4,000 people); common triggers are 3–30 Hz, most often 16–25 Hz.
- **Evidence:** Regulatory + Strong clinical consensus.
- **Design translation:**
  - Never use rapid strobing for character "excitement", glitch effects, or celebration sparkle; cap any luminance flicker at ≤3 per second.
  - Avoid full-screen or large red flashes entirely (e.g., "error" pulses).
  - Confetti and particle bursts: keep high-contrast flicker small in area and short.
  - **Anti-pattern:** a "power-up" moment where the robot's face flashes white-red rapidly.
- **Sources:**
  - W3C. Understanding SC 2.3.1: Three Flashes or Below Threshold. https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html
  - Epilepsy Society (UK). Photosensitive epilepsy. https://epilepsysociety.org.uk/node/3176
  - Fisher, R. S., et al. (2022). Visually sensitive seizures: An updated review by the Epilepsy Foundation. *Epilepsia*. https://repository.essex.ac.uk/34275/1/Epilepsia%20-%202022%20-%20Fisher%20-%20Visually%20sensitive%20seizures%20An%20updated%20review%20by%20the%20Epilepsy%20Foundation.pdf

### C3. Vestibular sensitivity is common, and specific motion types trigger it
- **Finding:** In a nationally representative US sample (n=5,086), 35.4% of adults aged 40+ showed vestibular dysfunction on a balance test, rising from 18.5% in their 40s to 85% at 80+ (note: test-based, not diagnosed disorder). WCAG 2.3.3 (Level AAA) asks that motion triggered by interaction can be disabled unless essential; parallax is the canonical trigger. Practitioner analysis lists large movement relative to the screen, multi-speed/parallax, motion mismatched with scroll, and large perceived depth/zoom as likely triggers; opacity, color and blur changes are unlikely to be. Apple's visionOS guidance warns against sustained oscillation, especially near 0.2 Hz.
- **Evidence:** Strong (prevalence) / Regulatory + Practitioner (triggers).
- **Design translation:**
  - Keep character travel distances small relative to the viewport; avoid flying across the full screen or zooming toward the camera.
  - No parallax layers behind characters; no slow continuous sway (a 5-second bob cycle is ~0.2 Hz, so keep amplitude tiny or let it stop).
  - When a character must relocate, fade out/in instead of traversing.
  - **Anti-pattern:** a full-screen 3D swoop of the mascot into the chat with camera dolly and depth parallax.
- **Sources:**
  - Agrawal, Y., Carey, J. P., Della Santina, C. C., Schubert, M. C., & Minor, L. B. (2009). Disorders of balance and vestibular function in US adults. *Archives of Internal Medicine*, 169(10), 938–944. https://pubmed.ncbi.nlm.nih.gov/19468085
  - W3C. Understanding SC 2.3.3: Animation from Interactions. https://w3c.github.io/wcag/understanding/animation-from-interactions.html
  - Head, V. (2015, updated 2020). Designing Safer Web Animation for Motion Sensitivity. *A List Apart*. https://alistapart.com/article/designing-safer-web-animation-for-motion-sensitivity
  - Apple. HIG: Motion. https://developer.apple.com/design/human-interface-guidelines/motion

### C4. Reduced motion means "reduce or replace", not "delete the character"
- **Finding:** The `prefers-reduced-motion: reduce` media feature signals a preference to remove, reduce or replace motion-based animation; non-essential motion should be disabled but essential meaning preserved (W3C technique C39). Apple's HIG says to make motion optional and never the only carrier of important information, supplementing with haptics or audio; it also says to let people cancel motion and avoid motion on frequent interactions. Android exposes "Remove animations"; detection is commonly via the animator duration scale, which practitioners report is unreliable across devices.
- **Evidence:** Regulatory + Practitioner.
- **Design translation:**
  - Build a substitution table: travel → fade/cross-dissolve; bounce/spring → instant state change with short opacity ease; idle loops → still pose; looping celebration → single static "happy" frame + haptic.
  - The character's *state* (listening, thinking, done, error) must still be legible with motion off: use pose, icon and text.
  - Test reduced-motion mode as a first-class design, not an afterthought; honor both OS setting and an in-app toggle.
  - **Anti-pattern:** removing the assistant character entirely under reduced motion, so state cues vanish.
- **Sources:**
  - MDN. prefers-reduced-motion. https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@media/prefers-reduced-motion
  - W3C. Technique C39: Using the CSS reduce-motion query to prevent motion. https://www.w3.org/WAI/WCAG22/Techniques/css/C39
  - Apple. HIG: Motion. https://developer.apple.com/design/human-interface-guidelines/motion
  - Jonnapanula, E. Android animations and reduced motion (practitioner). https://dev.to/eevajonnapanula/android-animations-and-reduced-motion-2em2

### C5. Animated peripherals capture attention and hurt reading; worse for attention-sensitive users
- **Finding:** Eye-tracking experiments on real web pages found salient (especially animated) ads near the text attracted overt attention and disrupted reading, strongest for ads placed close to the text (Simola et al. 2011). The "seductive details" effect shows that interesting but irrelevant additions reduce recall and comprehension (Harp & Mayer 1998). W3C cites people with attention deficits as particularly affected by moving content. ADHD-specific studies of animated UI distraction were not found.
- **Evidence:** Moderate–Strong (general population); ADHD-specific is a gap.
- **Design translation:**
  - A character must be still while the user reads, types or decides; react *after* the user acts.
  - Place characters outside the reading column; never animate next to an input in focus.
  - Every motion must carry information (status, feedback); motion that conveys nothing is a seductive detail.
  - **Anti-pattern:** a mascot that fidgets in the margin of a long legal or form screen.
- **Sources:**
  - Simola, J., Kuisma, J., Öörni, A., Uusitalo, L., & Hyönä, J. (2011). The impact of salient advertisements on reading and attention on web pages. *Journal of Experimental Psychology: Applied*, 17(2). https://doi.org/10.1037/a0024042
  - Harp, S. F., & Mayer, R. E. (1998). How seductive details do their damage. *Journal of Educational Psychology*, 90(3), 414–434. (pages per secondary source; DOI not re-checked)
  - W3C. Understanding SC 2.2.2. https://www.w3.org/WAI/WCAG22/Understanding/pause-stop-hide.html

### C6. Characters give only a small boost to understanding; design for cognitive load
- **Finding:** A meta-analysis of 43 studies (3,088 participants) found animated pedagogical agents had a small but significant positive effect on learning, larger for K-12 than adults, and agents using on-screen text outperformed narrating agents. Benefits are context-dependent, not automatic.
- **Evidence:** Strong (meta-analysis), small effect.
- **Design translation:**
  - Justify a character by function (signaling state, guiding attention to the relevant element), not by an assumed "persona effect".
  - Gaze and pointing toward the relevant UI element are the cheapest useful behaviors; continuous emoting is not.
  - Keep the character smaller than the content it supports.
  - **Anti-pattern:** a large talking agent narrating instructions that are also on screen.
- **Sources:**
  - Schroeder, N. L., Adesope, O. O., & Gilbert, R. B. (2013). How Effective are Pedagogical Agents for Learning? A Meta-Analytic Review. *Journal of Educational Computing Research*, 49(1), 1–39. https://doi.org/10.2190/EC.49.1.a

### C7. Autistic users: predictability over surprise
- **Finding:** Schadenberg et al. varied a robot's behavioral variability with 24 autistic children: in the less predictable condition children stayed behaviorally engaged but looked progressively less at task-relevant locations, preliminary evidence that predictability keeps children in a learning-ready state. KASPAR, a robot used in autism therapy, was deliberately designed with a simplified, minimally expressive face, and its developers note unreliable responses can upset children. Robins et al.'s longitudinal work showed gains in imitation and turn-taking with a simple humanoid.
- **Evidence:** Moderate — small samples, mostly children, therapy contexts.
- **Design translation:**
  - Same event → same character response (allow tiny variation in timing, not in meaning).
  - Put "surprise" behaviors (Easter eggs, random idles) behind a setting, or make them rare and gentle; never in critical flows.
  - Offer a calm mode: simplified expressions, no sudden movement, sound off.
  - **Anti-pattern:** a robot that responds to the same tap with a different random emotion each time.
- **Sources:**
  - Schadenberg, B. R., Reidsma, D., Evers, V., Davison, D. P., Li, J. J., Heylen, D. K. J., et al. (2021). Predictable Robots for Autistic Children. *ACM TOCHI*, 28(5), Art. 36. https://doi.org/10.1145/3468849
  - Wood, L. J., Zaraki, A., Robins, B., & Dautenhahn, K. (2019/2021). Developing Kaspar: A Humanoid Robot for Children with Autism. *International Journal of Social Robotics*, 13(3), 491–508. https://pmc.ncbi.nlm.nih.gov/articles/PMC8550690
  - Robins, B., Dautenhahn, K., te Boekhorst, R., & Billard, A. (2005). Robotic assistants in therapy and education of children with autism. *Universal Access in the Information Society*, 4(2), 105–120. https://doi.org/10.1007/s10209-005-0116-3

### C8. Screen-reader users need the character's *state*, not its animation
- **Finding:** WCAG 4.1.3 (Level AA) requires status messages to be programmatically exposed so assistive tech announces them without moving focus (role="status", aria-live="polite", role="alert" for urgent). A progress bar alone is not announced; a visually hidden polite live region updated alongside it is the recommended technique (ARIA25). Combining aria-live with role="alert" can double-announce in VoiceOver.
- **Evidence:** Regulatory + Practitioner (MDN).
- **Design translation:**
  - Map each meaningful character state to a short text status ("Listening", "Thinking…", "Done: appointment booked"); announce it via polite live region.
  - Mark purely decorative character layers as hidden from assistive tech; announce only state changes, never idle motion.
  - Throttle announcements (no "thinking" re-announced every second); use aria-busy during multi-step loads.
  - **Anti-pattern:** an animated "thinking" robot with no text equivalent, leaving blind users unsure if anything is happening.
- **Sources:**
  - W3C. Understanding SC 4.1.3: Status Messages. https://www.w3.org/WAI/WCAG21/Understanding/status-messages
  - W3C. Technique ARIA25 (progress bar + polite live region). https://www.w3.org/WAI/WCAG22/Techniques/aria/ARIA25
  - MDN. ARIA live regions. https://developer.mozilla.org/docs/Web/Accessibility/ARIA/Guides/Live_regions

### C9. Older adults: slower processing, more balance issues, less taste for cuteness
- **Finding:** Processing-speed theory attributes much age-related cognitive decline to slower mental operations (Salthouse 1996). Vestibular dysfunction rises steeply with age (85% at 80+, C3), and older respondents report less positive feelings about cuteness (B3). A mixed-methods study (90 respondents aged 60+) recommends shorter segments, slower pacing, one information unit at a time, no flashing, and synchronized audio with visual cues for animated information.
- **Evidence:** Strong (processing speed, vestibular) / Moderate–weak for animation-specific guidance (small, survey-based).
- **Design translation:**
  - Let important character reactions hold longer (end pose readable for ≥1 s) and never auto-advance on animation end.
  - Show one character state at a time; avoid simultaneous moving elements.
  - Pair motion with text and optionally sound/haptics; keep motion small (vestibular load).
  - **Anti-pattern:** a fast, multi-element celebratory sequence that auto-dismisses after 800 ms.
- **Sources:**
  - Salthouse, T. A. (1996). The processing-speed theory of adult age differences in cognition. *Psychological Review*, 103(3), 403–428. https://doi.org/10.1037/0033-295X.103.3.403
  - Yang, X., & Gan, F. (2025). Age-friendly design framework for information animations: a mixed-method research validation. *Frontiers in Psychology*. https://doi.org/10.3389/fpsyg.2025.1557924

### Accessibility checklist

- [ ] No idle/ambient loop runs >5 s next to other content without stopping or an off switch (WCAG 2.2.2).
- [ ] No flashing >3 per second; no large or saturated-red flashes (WCAG 2.3.1).
- [ ] Interaction-triggered motion can be disabled; OS reduced-motion and an in-app toggle are both honored (WCAG 2.3.3, C39).
- [ ] Reduced-motion substitution table exists (travel → fade, springs → instant, loops → still pose, celebration → static frame + haptic).
- [ ] Character state remains legible without motion (pose + icon + text).
- [ ] No parallax, full-screen traversal, camera zoom or sustained ~0.2 Hz sway.
- [ ] Character is still while the user reads, types or decides; reacts only after input.
- [ ] Every character state has a text equivalent announced via polite live region; decorative layers hidden from AT (WCAG 4.1.3).
- [ ] Same event → same response; surprise/random behaviors are rare, gentle and optional (calm mode available).
- [ ] Reaction end poses hold long enough to read; nothing auto-advances on animation end.
- [ ] Motion is never the only carrier of meaning; haptics/sound/text supplement it.
- [ ] Animation can be skipped or interrupted; the user never waits for a character to finish.

---


## Gaps / contested points

- **ADHD-specific evidence** on animated UI characters was not found; recommendations rely on general attention-capture research and W3C rationale.
- **Older adults and animation speed**: no robust controlled study found on optimal transition durations; guidance is inferred from processing-speed and vestibular data plus small survey studies.
- **Vestibular prevalence**: the 35% figure is test-based balance dysfunction in 40+ US adults, not diagnosed motion sensitivity; there is no good prevalence figure for "motion sensitivity to screens".
- **Android reduced-motion detection** has no single official API equivalent to iOS `isReduceMotionEnabled` on all versions; practitioner reports of inconsistent behavior should be tested per device.
