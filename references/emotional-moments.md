# Emotional moments: waiting, success, error, feedback

## Contents

- **A. Waiting and loading**
  - 1. Uncertain, unexplained waits feel longer and worse
  - 2. Occupied time feels shorter, but only when the occupation is relevant
  - 3. Labor illusion: visible effort raises perceived value, even with a longer wait
  - 4. Progress indicators reduce anxiety, even when inaccurate
  - 5. The shape and texture of progress change felt duration
  - 6. Skeleton screens: weaker evidence than their popularity suggests
  - 7. Response-time limits set where feedback must appear
- **B. Memory of an experience: peaks, ends, and errors**
  - 8. Peak-end rule and duration neglect
  - 9. Frustration is costly, and errors are its main source
  - 10. Error tone: specific, non-blaming, and an apology helps attitude but not performance
  - 11. Humor in errors helps only when nothing is at stake
- **C. First impressions and aesthetics**
  - 12. Visual appeal is judged in tens of milliseconds
  - 13. Aesthetic-usability effect: beauty colors judgments of ease
- **D. Progress, reward, and celebration**
  - 14. Goal gradient and endowed progress: motivation rises near the finish
  - 15. Unfinished tasks pull people back (Ovsiankina), but are not better remembered (Zeigarnik)
  - 16. Delight habituates, and spacing restores it
  - 17. Uncertain rewards drive repetition, so use them sparingly and honestly
  - 18. Effort heuristic and IKEA effect: people value what took effort, if the effort succeeded
- **E. Micro-interactions and multisensory feedback**
  - 19. Micro-interaction anatomy: trigger, rules, feedback, loops and modes
  - 20. Haptics: crisp, consistent, and scaled to importance
  - 21. Sound: earcons and auditory icons trade learnability against annoyance
  - 22. Empty states: status, a learning cue, a direct path
  - 23. Faces trigger fast, automatic emotional responses, so expressions must be earned
- **Timing reference table**
- **Gaps / contested points**


Scope: waiting, loading, progress, success, error, empty states, first impressions, and multisensory feedback (visual, haptic, sound). This file supports the skill thesis: an interface moment feels alive when its behavior carries meaning, meaning it answers what the user did and shows what the system is really doing. Decoration does not do this.

Evidence labels:
- **Strong**: peer-reviewed, replicated, or field-tested.
- **Moderate**: peer-reviewed but a single study, small sample, or lab-only.
- **Practitioner**: platform guidelines or industry research.
- **Contested**: evidence conflicts or replications failed.

Citation note: every source below was checked to exist (authors, year, venue). Where only an abstract or a secondary summary could be read, the finding says so.

---

## A. Waiting and loading

### 1. Uncertain, unexplained waits feel longer and worse
- **Finding:** Maister's 1985 service-queue propositions hold that uncertain waits feel longer than known ones, unexplained waits feel longer than explained ones, and anxiety lengthens perceived time. Hui & Tse (1996) tested this experimentally. Telling people the wait duration improved how acceptable the wait felt and how they felt about it. It did not shorten the perceived duration itself. The information had no effect on short waits. Duration information mattered most for intermediate waits, and queue-position information mattered relatively more for long ones. Norman (2009) restates the principles for designers: emotions dominate, and the memory of a wait matters more than the wait itself.
- **Evidence:** Strong. Maister's propositions are foundational but conceptual. Hui & Tse is a controlled experiment in a top marketing journal and is widely cited.
- **Design translation:**
  - Show the cause of a wait (for example "checking 3 sources", "uploading 2 of 5"), not only the fact of it. An explained wait is more acceptable even when it is no shorter.
  - Change what you show as the wait gets longer: nothing for short waits, an estimate for medium ones, position or steps for long ones.
  - A character can make the reason visible by turning toward the thing it is waiting on (a server icon, a document), which gives the wait an object.
  - **Anti-pattern:** a looping mascot with no relation to the actual cause of the delay. It signals "busy" and adds no certainty.
- **Sources:**
  - Maister, D. H. (1985). The psychology of waiting lines. In J. A. Czepiel, M. R. Solomon & C. F. Surprenant (Eds.), *The Service Encounter* (pp. 113–123). Lexington Books. https://davidmaister.com/?p=747
  - Hui, M. K., & Tse, D. K. (1996). What to tell consumers in waits of different lengths: An integrative model of service evaluation. *Journal of Marketing, 60*(2), 81–90. https://doi.org/10.2307/1251932
  - Norman, D. A. (2009). Designing waits that work. *MIT Sloan Management Review, 50*(4), 23–28. https://sloanreview.mit.edu/article/designing-waits-that-work/ (2008 draft: https://jnd.org/the-psychology-of-waiting-lines/)

### 2. Occupied time feels shorter, but only when the occupation is relevant
- **Finding:** Maister's best-known proposition is that occupied time feels shorter than unoccupied time. Related propositions say that pre-process waits feel longer than in-process waits, and that solo waits feel longer than shared ones. Osuna (1985) modeled the psychological cost of waiting as stress that builds up across the wait, so its cost grows over time.
- **Evidence:** Moderate. The proposition is widely replicated in service research. Its direct transfer to software is mostly practitioner reasoning, and Osuna's work is a formal model, not an experiment.
- **Design translation:**
  - Make the user feel "in process" early. Let them start the next input (name the file, choose options) while the upload runs. Prefer this over entertaining them.
  - A useful occupation (a preview, a partial result, a tip that bears on the current task) beats a mini-game. A distraction unrelated to the task highlights that the user is still waiting.
  - **Anti-pattern:** filling every wait with "fun facts" or idle animations. Repeated across sessions, they become noise and read as stalling.
- **Sources:**
  - Maister (1985), above.
  - Osuna, E. E. (1985). The psychological cost of waiting. *Journal of Mathematical Psychology* (volume/pages not verified). (Citation confirmed in later literature, e.g. Koçaş 2015 extension: https://research.sabanciuniv.edu/26958; full text not read.)

### 3. Labor illusion: visible effort raises perceived value, even with a longer wait
- **Finding:** Across five experiments (travel search, online dating), Buell & Norton (2011) found that when a site showed the work it was doing, people valued the service more and could prefer a slower site to an instant one with identical results. A longer wait without visible work lowered value. Buell, Kim & Tsay (2017) extended this to *operational transparency*. When customers could see the cooks and the cooks could see the customers, customer-reported quality rose by 22.2% and throughput time fell by 19.2% in a field experiment. Customers perceived more effort and appreciated the staff more.
- **Evidence:** Strong. Multiple experiments plus a field experiment, published in *Management Science*.
- **Design translation:**
  - Visualize real intermediate steps: the actual items searched, sources read, fields validated. Effort the user can see is what earns credit.
  - A character can perform the work in a way that is tied to the real process. For example, it flips through cards matching the actual result count, then stops when the data arrives. It must not keep acting after the work is done.
  - Make the transparency run both ways when you can. Show the user's contribution being used ("using the 3 dates you picked").
  - **Anti-pattern:** fake delays or theatrical "thinking..." on instant operations. Users detect it on repeat use, and it turns the labor illusion into distrust. Add artificial steps only when they explain real work.
- **Sources:**
  - Buell, R. W., & Norton, M. I. (2011). The labor illusion: How operational transparency increases perceived value. *Management Science, 57*(9), 1564–1579. https://doi.org/10.1287/mnsc.1110.1376
  - Buell, R. W., Kim, T., & Tsay, C.-J. (2017). Creating reciprocal value through operational transparency. *Management Science, 63*(6), 1673–1695. https://doi.org/10.1287/mnsc.2015.2411 (preprint: https://papers.ssrn.com/abstract=2449029)

### 4. Progress indicators reduce anxiety, even when inaccurate
- **Finding:** Myers (1985) introduced and tested "percent-done progress indicators". Users preferred systems that showed progress, and progress bars lowered anxiety. Myers later observed that users tolerated inaccurate indicators and still preferred them to none. Nielsen's response-time guidance asks for a percent-done indicator for operations over about 10 s. Where the total is unknown, he suggests showing running progress (items done, current item name) over a generic spinner.
- **Evidence:** Strong, as a long-standing and widely adopted finding. Myers' original experiment is small and dated.
- **Design translation:**
  - Hierarchy of honesty: real percent, then running count of known units, then named current step, then an indeterminate spinner as a last resort.
  - Pair a character's progress gesture with real progress, so its posture or position advances with completed work and is not a loop.
  - **Anti-pattern:** a bar that reaches 99% and sits there. It produces a negative peak exactly at the end (see finding 9).
- **Sources:**
  - Myers, B. A. (1985). The importance of percent-done progress indicators for computer-human interfaces. *Proc. CHI '85*, 11–17. https://doi.org/10.1145/317456.317459
  - Nielsen, J. (1993/2014). Response times: The 3 important limits. Nielsen Norman Group. https://www.nngroup.com/articles/response-times-3-important-limits/

### 5. The shape and texture of progress change felt duration
- **Finding:** Harrison, Amento, Kuznetsov & Bell (2007) had participants compare pairs of progress bars of identical real duration (5.5 s). Perceived speed depended on how progress unfolded over time. As summarized secondhand, bars that were slow early and sped up near the end ("fast power") were preferred, and pauses and slowdowns hurt. Harrison, Yeo & Hudson (2010) then tested visual texture. Ribbing that moved backwards with deceleration made bars feel about 11% faster than a solid bar of identical duration.
- **Evidence:** Moderate. Peer-reviewed (UIST, and CHI with an honorable mention), lab-only, short durations. The curve details were read via secondary summaries, not the full PDF.
- **Design translation:**
  - Front-load uncertainty and back-load speed. If you have to smooth progress, absorb stalls early and let the final stretch accelerate.
  - Motion inside the indicator should flow against the fill direction to increase felt speed. A character "pushing" the bar forward against a backward texture uses the same effect.
  - End with a clear, quick completion beat (snap to 100%, then the result) and no lingering.
  - **Anti-pattern:** stalls late in the process, or a decelerating finish. Both land on the "end" part of peak-end memory.
- **Sources:**
  - Harrison, C., Amento, B., Kuznetsov, S., & Bell, R. (2007). Rethinking the progress bar. *Proc. UIST '07*, 115–118. https://doi.org/10.1145/1294211.1294231 · https://kilthub.cmu.edu/articles/journal_contribution/Rethinking_the_Progress_Bar/6470396/1 (project page: https://www.chrisharrison.net/index.php/Research/ProgressBars)
  - Harrison, C., Yeo, Z., & Hudson, S. E. (2010). Faster progress bars: Manipulating perceived duration with visual augmentations. *Proc. CHI '10*, 1545–1548. https://doi.org/10.1145/1753326.1753556

### 6. Skeleton screens: weaker evidence than their popularity suggests
- **Finding:** NN/g (2023) recommends content-placeholder skeletons for full-page loads under about 10 s, nothing for loads under 1 s, and progress bars past 10 s. Frame-only skeletons are discouraged because they look broken. Evidence on the effect itself conflicts. Mejtoft et al. (2018) found higher average perceived speed with skeletons than with spinners, reportedly not statistically significant. A practitioner A/B test by Viget (2017, n ≈ 136) found skeletons *worst*: about 2.8 s perceived, against about 2.4 s for a spinner and 2.3 s for a blank screen. Viget suggested that novelty draws attention to the wait.
- **Evidence:** Contested. Small samples, mixed directions, no strong replication.
- **Design translation:**
  - Use skeletons for layout prediction (the user learns where content will appear), not as a speed trick. They pay off in familiar, repeated screens.
  - Keep shimmer subtle or static, and honor reduced-motion settings. Animated placeholders can distract or create accessibility problems.
  - **Anti-pattern:** a skeleton that does not match the final layout. The content jumps on arrival and breaks the user's prediction.
- **Sources:**
  - Tankala, S. (2023). Skeleton screens 101. Nielsen Norman Group. https://www.nngroup.com/articles/skeleton-screens/
  - Mejtoft, T., Långström, A., & Söderström, U. (2018). The effect of skeleton screens: Users' perception of speed and ease of navigation. *Proc. ECCE '18*. https://doi.org/10.1145/3232078.3232086
  - Viget (2017). A bone to pick with skeleton screens. https://www.viget.com/articles/a-bone-to-pick-with-skeleton-screens (practitioner)

### 7. Response-time limits set where feedback must appear
- **Finding:** Miller (1968) argued that responses slower than about 2 s break conversational flow. Card, Moran & Newell's Model Human Processor puts the perceptual cycle near 100 ms. Events closer together than that fuse, which is why about 0.1 s reads as cause-and-effect. Nielsen's limits follow from this: 0.1 s feels instantaneous (direct manipulation), 1 s keeps the train of thought, 10 s is the limit of attention. IBM's Doherty & Thadani (1982) argued that productivity rises sharply when response time falls below about 400 ms. This figure is widely quoted, but its primary text was not read here.
- **Evidence:** Strong for the 0.1/1/10 s structure, which is consistent across decades. Moderate for the 400 ms figure, which comes from an industry report via secondary sources.
- **Design translation:**
  - Acknowledge any input within 100 ms (press state, haptic tick, a character's glance toward the touch), even if the result takes longer. Acknowledgement and result are separate moments.
  - From 1 s to 10 s, show that the system is busy and what it is doing. Past 10 s, show an estimate plus a way to leave or cancel.
  - **Anti-pattern:** a celebratory or "thinking" animation whose minimum length pushes a 200 ms operation past 1 s. Motion should never be slower than the work it represents.
- **Sources:**
  - Miller, R. B. (1968). Response time in man-computer conversational transactions. *Proc. AFIPS Fall Joint Computer Conference*, 267–277. https://doi.org/10.1145/1476589.1476628
  - Card, S. K., Moran, T. P., & Newell, A. (1983). *The Psychology of Human-Computer Interaction*. Lawrence Erlbaum.
  - Nielsen (1993/2014), above.
  - Doherty, W. J., & Thadani, A. J. (1982). The economic value of rapid response time. IBM report GE20-0752-0. https://web.archive.org/web/20190918180647/http://www.vm.ibm.com/devpages/jelliott/evrrt1.html

---

## B. Memory of an experience: peaks, ends, and errors

### 8. Peak-end rule and duration neglect
- **Finding:** Fredrickson & Kahneman (1993) showed that retrospective ratings of film clips were driven by peak and end affect, and duration was largely neglected. Kahneman et al. (1993) found that people chose to repeat a *longer* cold-water trial whose final 30 s was slightly less painful. Redelmeier & Kahneman (1996) found the same peak-and-end weighting in real colonoscopy and lithotripsy patients. Procedure length (4–69 min) barely mattered. In a randomized trial with 682 patients, Redelmeier, Katz & Kahneman (2003) found that adding a gentler ending improved how the whole procedure was remembered.
- **Evidence:** Strong. Lab work plus a large randomized clinical trial. Later work qualifies duration neglect but does not overturn it.
- **Design translation:**
  - Spend craft on two moments per flow: the most intense one (often an error or a wait) and the last one. Middle steps need clarity, not flourish.
  - Design a soft landing after a hard step. After an error is resolved, end on a calm, specific confirmation rather than dropping the user back on a neutral screen.
  - A character's strongest expression belongs at the end of a meaningful task, not at app launch.
  - **Anti-pattern:** a big success animation in the middle of a flow followed by a confusing final step. The end overrides the peak.
- **Sources:**
  - Fredrickson, B. L., & Kahneman, D. (1993). Duration neglect in retrospective evaluations of affective episodes. *Journal of Personality and Social Psychology, 65*(1), 45–55. https://doi.org/10.1037/0022-3514.65.1.45
  - Kahneman, D., Fredrickson, B. L., Schreiber, C. A., & Redelmeier, D. A. (1993). When more pain is preferred to less: Adding a better end. *Psychological Science, 4*(6), 401–405. https://doi.org/10.1111/j.1467-9280.1993.tb00589.x
  - Redelmeier, D. A., & Kahneman, D. (1996). Patients' memories of painful medical treatments. *Pain, 66*(1), 3–8. https://doi.org/10.1016/0304-3959(96)02994-6
  - Redelmeier, D. A., Katz, J., & Kahneman, D. (2003). Memories of colonoscopy: A randomized trial. *Pain, 104*(1–2), 187–194. https://pubmed.ncbi.nlm.nih.gov/12855328/

### 9. Frustration is costly, and errors are its main source
- **Finding:** Ceaparu et al. (2004) found that 47–53% of users' computer time was lost to frustrating episodes. The figure stayed above 38% with extreme cases removed. Error messages, dropped connections, long downloads, and hard-to-find features were the top causes. In a workplace study, Lazar, Jones & Shneiderman (2006) found 42–43% of time lost. Frustration severity rose with time lost and with how important the task was.
- **Evidence:** Strong for the direction; the exact percentages vary with method. Peer-reviewed, self-report diaries.
- **Design translation:**
  - Treat errors as the main negative peak of a flow and spend real design effort on recovery: preserve input, say what to do next, and offer a one-tap retry.
  - Scale emotional expression to what is at stake. A failed payment calls for a calm, serious state. A failed avatar upload can be lighter.
  - A character should show concern or attention toward the problem area (look at the failed field), not a sad face in a corner.
  - **Anti-pattern:** a cute "oops" illustration that takes space from the actual fix instructions.
- **Sources:**
  - Ceaparu, I., Lazar, J., Bessiere, K., Robinson, J., & Shneiderman, B. (2004). Determining causes and severity of end-user frustration. *International Journal of Human-Computer Interaction, 17*(3), 333–356. https://www.cs.umd.edu/users/ben/Ceaparu2004Determining.pdf
  - Lazar, J., Jones, A., & Shneiderman, B. (2006). Workplace user frustration with computers: An exploratory investigation of the causes and severity. *Behaviour & Information Technology, 25*(3), 239–251. https://doi.org/10.1080/01449290500196963

### 10. Error tone: specific, non-blaming, and an apology helps attitude but not performance
- **Finding:** Shneiderman's early experiments found that more specific, positive, constructive messages improved correction rates and satisfaction compared with hostile or cryptic ones ("FATAL ERROR", codes). Tzeng (2004) had 269 students play a guessing game. Apologetic feedback improved attitudes toward the program, but actual performance still dominated their judgments. The CASA paradigm (Nass, Steuer & Tauber 1994) explains why tone matters: people apply social rules like politeness and reciprocity to computers.
- **Evidence:** Moderate. Classic experiments, older or student samples. The CASA mechanism is strong and widely replicated.
- **Design translation:**
  - Assign blame accurately. If the system failed, say so ("We couldn't reach the server"). If the user's input is invalid, describe the input, not the person.
  - A short apology is worth including when the system is at fault. It never replaces fixing the problem or giving a way forward.
  - A character can "own" a system error (turning toward the broken connection) but should never react as if the user did something wrong.
  - **Anti-pattern:** cheerful apologies repeated on every retry. Reciprocity turns into a sense of being managed.
- **Sources:**
  - Shneiderman, B. (1982). System message design: Guidelines and experimental results. In A. Badre & B. Shneiderman (Eds.), *Directions in Human/Computer Interaction*. Ablex. Also: Shneiderman, B. (1982). Designing computer system messages. *Communications of the ACM, 25*(9), 610–611. https://doi.org/10.1145/358628.358639 (abstract: https://lccd.umiacs.umd.edu/node/17064)
  - Tzeng, J.-Y. (2004). Toward a more civilized design: Studying the effects of computers that apologize. *International Journal of Human-Computer Studies, 61*(3), 319–345. https://doi.org/10.1016/j.ijhcs.2004.01.002
  - Nass, C., Steuer, J., & Tauber, E. R. (1994). Computers are social actors. *CHI '94*, 72–78. https://doi.org/10.1145/191666.191703

### 11. Humor in errors helps only when nothing is at stake
- **Finding:** No controlled study was found that cleanly measures the effect of humor in error messages on usability. Google's technical-writing guidance advises against humor in errors because frustrated users are not receptive to it and humor translates poorly across cultures. A small Wizard-of-Oz thesis study (n = 30) found users more satisfied with a neutral voice-assistant personality than with humorous ones during communication breakdowns (unpublished student work, so treat it as weak).
- **Evidence:** Practitioner. Contested, with no strong experimental base.
- **Design translation:**
  - Use humor only when stakes are low, the user is not blocked, and the moment repeats rarely: a 404 page, an empty state, a playful easter egg.
  - Never use humor in payment, health, legal, data-loss, or identity errors, or on any error the user sees repeatedly.
  - If a character has a playful voice, give it a "serious mode" that activates automatically on high-stakes errors. That restraint reads as character.
  - **Anti-pattern:** a pun in a failed bank transfer message.
- **Sources:**
  - Google (n.d.). Error messages: Set the right tone. Technical Writing course. https://developers.google.com/tech-writing/error-messages/set-tone (practitioner)
  - Kyhn & Clausen (Aalborg University master's thesis). https://projekter.aau.dk/projekter/files/474692605/P10___Kyhn___Clausen.pdf (unverified authorship details; weak evidence)

---

## C. First impressions and aesthetics

### 12. Visual appeal is judged in tens of milliseconds
- **Finding:** Lindgaard et al. (2006) showed that appeal ratings of homepages after 50 ms correlated highly with ratings after 500 ms, so a first judgment forms almost instantly. Tuch et al. (2012) found that visual complexity and prototypicality affect aesthetic judgments within 17 ms. Low complexity and high prototypicality were preferred, and the prototypicality effect grew with longer exposure.
- **Evidence:** Strong. Replicated across studies and labs.
- **Design translation:**
  - The first frame of an onboarding or splash screen should already be calm and familiar in layout. Motion should arrive *after* a stable, legible frame.
  - A character's first appearance should be in a resting, readable pose, not mid-flourish. Recognition comes before personality.
  - **Anti-pattern:** an intro animation that starts in visual chaos (particles, bursts) and only resolves later. The judgment is made before it resolves.
- **Sources:**
  - Lindgaard, G., Fernandes, G., Dudek, C., & Brown, J. (2006). Attention web designers: You have 50 milliseconds to make a good first impression! *Behaviour & Information Technology, 25*(2), 115–126. https://doi.org/10.1080/01449290500330448
  - Tuch, A. N., Presslaber, E. E., Stöcklin, M., Opwis, K., & Bargas-Avila, J. A. (2012). The role of visual complexity and prototypicality regarding first impression of websites. *International Journal of Human-Computer Studies, 70*(11), 794–811. https://research.google/pubs/pub38315/

### 13. Aesthetic-usability effect: beauty colors judgments of ease
- **Finding:** Kurosu & Kashimura (1995) rated 26 ATM layouts and found that apparent usability correlated more strongly with aesthetics than with inherent usability. Tractinsky, Katz & Ikar (2000) used an ATM simulation and found that perceived aesthetics and perceived usability stayed strongly correlated *after* use. The aesthetic level affected post-use usability ratings, while actual usability did not.
- **Evidence:** Moderate. Replicated across cultures, but later work shows the link depends on context and on how usability is measured.
- **Design translation:**
  - Polish in a moment buys some tolerance for friction, but it does not replace fixing friction. Count it as goodwill, not as a solution.
  - Character craft (consistent proportions, clean motion) works as a trust signal. Sloppy motion lowers perceived quality of the whole product.
  - **Anti-pattern:** using polish to cover a broken flow. Goodwill drains quickly once real errors repeat (see finding 9).
- **Sources:**
  - Kurosu, M., & Kashimura, K. (1995). Apparent usability vs. inherent usability: Experimental analysis on the determinants of the apparent usability. *CHI '95 Conference Companion*, 292–293. https://chi1995.chistatic.hosting.acm.org/proceedings/shortppr/mk_bdy.htm
  - Tractinsky, N., Katz, A. S., & Ikar, D. (2000). What is beautiful is usable. *Interacting with Computers, 13*(2), 127–145. https://doi.org/10.1016/S0953-5438(00)00031-X

---

## D. Progress, reward, and celebration

### 14. Goal gradient and endowed progress: motivation rises near the finish
- **Finding:** Kivetz, Urminsky & Zheng (2006) found that coffee-card customers bought more often as they neared a free coffee. A 12-stamp card with 2 stamps already filled was completed faster than a plain 10-stamp card (median about 10 vs 15 days). Nunes & Drèze (2006) found the same at a car wash: an 8-stamp card and a 10-stamp card with 2 free stamps required equal effort, but the "endowed" card produced more completions and faster visits.
- **Evidence:** Strong. Field experiments, widely replicated.
- **Design translation:**
  - Count progress the user has already made (completed profile fields, imported data) as step one done. This must be true, not invented.
  - Intensify feedback as the goal approaches: tighter haptic ticks, a character leaning forward, and a final step shown as "one left".
  - **Anti-pattern:** fake head-starts ("You're 20% done!" on an empty form). Once users notice, the endowed effect turns into distrust.
- **Sources:**
  - Kivetz, R., Urminsky, O., & Zheng, Y. (2006). The goal-gradient hypothesis resurrected. *Journal of Marketing Research, 43*(1), 39–58. https://business.columbia.edu/sites/default/files-efs/pubfiles/1200/goalgradient.pdf
  - Nunes, J. C., & Drèze, X. (2006). The endowed progress effect: How artificial advancement increases effort. *Journal of Consumer Research, 32*(4), 504–512. https://doi.org/10.1086/500480

### 15. Unfinished tasks pull people back (Ovsiankina), but are not better remembered (Zeigarnik)
- **Finding:** A 2025 meta-analysis by Ghibellini & Meier found no universal memory advantage for interrupted tasks: across the studies, interrupted and completed tasks were recalled at roughly equal rates. The *tendency to resume* interrupted tasks (the Ovsiankina effect) held up as general; secondary summaries report that about two-thirds of people resume. The popular UX claim that unfinished items "stick in memory" therefore overreaches.
- **Evidence:** Contested for Zeigarnik (memory). Strong for Ovsiankina (resumption).
- **Design translation:**
  - Design for resumption, not recall: when the user returns, show the exact interrupted state with one action to continue.
  - A character can "hold the place" (resting near the unfinished card). This is a gentle cue that works without guilt messaging.
  - **Anti-pattern:** nagging notifications built on "your brain can't stop thinking about it". The memory premise is weak, and the pressure feels manipulative.
- **Sources:**
  - Ghibellini, R., & Meier, B. (2025). Interruption, recall and resumption: A meta-analysis of the Zeigarnik and Ovsiankina effects. *Humanities and Social Sciences Communications, 12*. https://doi.org/10.1057/s41599-025-05000-w

### 16. Delight habituates, and spacing restores it
- **Finding:** Hedonic adaptation means repeated pleasant stimuli lose intensity (Frederick & Loewenstein, 1999). Nelson & Meyvis (2008) showed across six studies that breaks disrupt adaptation. A 3-minute massage interrupted by a 20 s break was rated better, and people would pay more to repeat it. Breaks also made unpleasant experiences *worse*. Interruptions intensify whatever comes after them.
- **Evidence:** Strong for adaptation. Moderate for the interruption effect: one paper with six studies plus follow-ups, including Nelson, Meyvis & Galak (2009) on TV ads.
- **Design translation:**
  - Ration celebration. Give a full success moment for rare, meaningful completions and a minimal acknowledgement for routine ones. Vary the moment with the significance of the event, not randomly.
  - Let a character have rest states. A pause between expressive behaviors keeps the next one fresh, which is the interruption effect applied to motion.
  - Never insert a break into a negative experience (for example, a pause before showing an error). Interruption intensifies negative states too.
  - **Anti-pattern:** confetti on every save. By the tenth time it is noise, and by the fiftieth it is irritation.
- **Sources:**
  - Frederick, S., & Loewenstein, G. (1999). Hedonic adaptation. In D. Kahneman, E. Diener & N. Schwarz (Eds.), *Well-Being: The Foundations of Hedonic Psychology* (pp. 302–329). Russell Sage Foundation. (Book chapter; no open URL verified.)
  - Nelson, L. D., & Meyvis, T. (2008). Interrupted consumption: Disrupting adaptation to hedonic experiences. *Journal of Marketing Research, 45*(6), 654–664. (Citation confirmed via JMR index; DOI not verified.)
  - Nelson, L. D., Meyvis, T., & Galak, J. (2009). Enhancing the television-viewing experience through commercial interruptions. *Journal of Consumer Research, 36*(2), 160–172. https://doi.org/10.1086/597030

### 17. Uncertain rewards drive repetition, so use them sparingly and honestly
- **Finding:** Shen, Hsee & Talloen (2019) found across four experiments that people repeated an action more for an uncertain reward than for a certain, financially better one. In one study, runners averaged about 14 laps for an uncertain reward against 7.5 laps for a known one. The effect appeared only when the uncertainty resolved *immediately* and only after repetition had started. The authors frame the motivator as the resolution of uncertainty itself.
- **Evidence:** Moderate. Peer-reviewed (*JCR*), with lab and field studies. Variable-ratio reinforcement in general has strong roots in behavioral research.
- **Design translation:**
  - Variety is acceptable in cosmetic, non-transactional feedback (a character's small reaction differs a little each time), so the moment does not feel canned.
  - Keep functional outcomes deterministic. Rewards, discounts, and status must not be randomized to drive compulsion.
  - **Anti-pattern:** slot-machine mechanics (random badges, loot animations) in a utility or civic app. This works like a dark pattern and erodes trust. See `ethics.md`.
- **Sources:**
  - Shen, L., Hsee, C. K., & Talloen, J. H. (2019). The fun and function of uncertainty: Uncertain incentives reinforce repetition decisions. *Journal of Consumer Research, 46*(1), 69–81. https://doi.org/10.1093/jcr/ucy062

### 18. Effort heuristic and IKEA effect: people value what took effort, if the effort succeeded
- **Finding:** Kruger et al. (2004) found that people rated poems, paintings, and armor higher when told they took longer to make. The effect was strongest when quality was hard to judge. Norton, Mochon & Ariely (2012) found that people valued products they assembled themselves (IKEA boxes, origami, Lego) more. The effect *disappeared* when the creation was destroyed or left incomplete.
- **Evidence:** Strong for IKEA (multiple studies). Moderate for the effort heuristic (classic, with replication attempts in progress).
- **Design translation:**
  - Make the user's contribution visible in the outcome, for example by showing the choices they made inside the final summary card. The success moment should feature *their* work.
  - Only invite effort that will succeed. If customization may fail or be lost, IKEA-style investment backfires.
  - A character can acknowledge what the user built (look at the finished item), shifting credit to the user rather than performing its own celebration.
  - **Anti-pattern:** losing user input on error. It destroys the IKEA effect at the worst possible moment.
- **Sources:**
  - Kruger, J., Wirtz, D., Van Boven, L., & Altermatt, T. W. (2004). The effort heuristic. *Journal of Experimental Social Psychology, 40*(1), 91–98. https://doi.org/10.1016/S0022-1031(03)00065-9
  - Norton, M. I., Mochon, D., & Ariely, D. (2012). The IKEA effect: When labor leads to love. *Journal of Consumer Psychology, 22*(3), 453–460. https://doi.org/10.1016/j.jcps.2011.08.002

---

## E. Micro-interactions and multisensory feedback

### 19. Micro-interaction anatomy: trigger, rules, feedback, loops and modes
- **Finding:** Saffer (2013) breaks a micro-interaction into four parts. The *trigger* (user or system) starts it, and *rules* define what happens. *Feedback* (visual, audio, haptic) communicates the rules. *Loops and modes* define how it changes over time and repetition. The framework is useful because it forces a decision about how a moment behaves on the 2nd and 100th occurrence, not just the first.
- **Evidence:** Practitioner. Influential book, not empirical.
- **Design translation:**
  - For every expressive moment, specify its loop: what changes after the first time (shorter, quieter, eventually skipped)? This puts finding 16 into practice.
  - Feedback should reveal the rule. If a character reacts, the reaction should teach the user something about what the system did.
  - Use long loops for growth: a character's behaviors can unlock with real usage history, which makes familiarity part of the design.
  - **Anti-pattern:** designing only the "first-time" version of a moment and shipping it unchanged for every use.
- **Sources:**
  - Saffer, D. (2013). *Microinteractions: Designing with Details*. O'Reilly Media. https://www.oreilly.com/library/view/microinteractions/9781449342760/

### 20. Haptics: crisp, consistent, and scaled to importance
- **Finding:** Hoggan, Brewster & Johnston (2008) showed that adding tactile feedback to touchscreen keyboards significantly improved text entry, bringing it close to physical-keyboard performance, in both static and mobile settings. Android guidance says to prefer crisp "clear" haptics, to use no haptics over "buzzy" ones for touch feedback, and to keep a keyclick signal around 10–20 ms. It also says to scale strength with importance, keep effects consistent, and co-design them with visuals and sound. Out-of-sync haptics can make users think the hardware is broken. Apple's HIG similarly asks for a causal one-to-one link between action and haptic, matched to the animation's intensity and sharpness, and warns that overuse dilutes meaning.
- **Evidence:** Strong for performance on touch input (peer-reviewed CHI). Practitioner for the platform rules.
- **Design translation:**
  - Reserve a distinct haptic "word" for each meaning (selection tick, success, warning, error) and never reuse it for decoration.
  - Ramp intensity as a target approaches (snapping, dragging toward a drop zone). This combines finding 14 with the Android "stronger near target" guidance.
  - Sync a character's contact moments (landing, tapping a card) with a single light haptic so it feels physical. Only do this for user-caused events.
  - **Anti-pattern:** long vibrations for routine taps, or haptics on scroll and animation ticks the user did not cause.
- **Sources:**
  - Hoggan, E., Brewster, S. A., & Johnston, J. (2008). Investigating the effectiveness of tactile feedback for mobile touchscreens. *Proc. CHI '08*, 1573–1582. https://doi.org/10.1145/1357054.1357300
  - Android Developers. Haptics design principles. https://developer.android.com/develop/ui/views/haptics/haptics-principles
  - Apple. Human Interface Guidelines: Playing haptics. https://developer.apple.com/design/human-interface-guidelines/playing-haptics

### 21. Sound: earcons and auditory icons trade learnability against annoyance
- **Finding:** Gaver (1986, 1989) proposed *auditory icons*: everyday sounds mapped by analogy to computer events (the SonicFinder at Apple). Blattner, Sumikawa & Greenberg (1989) proposed *earcons*: abstract, structured musical motifs. Amer & Johnson (2018) found that people learned auditory-icon mappings faster but *preferred* earcons, and expected auditory icons to become more irritating with repetition. Earlier home-setting research also reported auditory icons becoming annoying over prolonged use.
- **Evidence:** Moderate. Classic design frameworks, with a few comparative studies of modest size.
- **Design translation:**
  - Use auditory-icon realism for rare, first-time, or low-frequency events (a document "sent"), where learnability matters most. Use short, quiet earcons for frequent events.
  - Build a small sonic family (shared timbre, varying pitch or contour per meaning) so sounds read as one product voice.
  - Default to silence for routine actions. Respect the device mute state, and offer an in-app sound toggle.
  - **Anti-pattern:** a character "voice" chirp on every interaction. This is the auditory version of confetti on every save.
- **Sources:**
  - Gaver, W. W. (1986). Auditory icons: Using sound in computer interfaces. *Human-Computer Interaction, 2*(2), 167–177. https://research.gold.ac.uk/id/eprint/15059
  - Gaver, W. W. (1989). The SonicFinder: An interface that uses auditory icons. *Human-Computer Interaction, 4*(1), 67–94. https://research.gold.ac.uk/id/eprint/15061
  - Blattner, M. M., Sumikawa, D. A., & Greenberg, R. M. (1989). Earcons and icons: Their structure and common design principles. *Human-Computer Interaction, 4*(1), 11–44. https://doi.org/10.1207/s15327051hci0401_1
  - Amer, T. S., & Johnson, T. L. (2018). Earcons versus auditory icons in communicating computing events: Learning and user preference. *International Journal of Technology and Human Interaction, 14*(4), 95–109. https://doi.org/10.4018/IJTHI.2018100106

### 22. Empty states: status, a learning cue, a direct path
- **Finding:** NN/g (Kaplan, 2021) gives three guidelines for empty states. First, communicate system status: distinguish loading, error, and truly empty, and never show "no records" while still loading. Second, provide in-context learning cues about what the area is for. Third, provide a direct path to the key task that fills it.
- **Evidence:** Practitioner, grounded in usability research.
- **Design translation:**
  - An empty state is a first impression for a feature (finding 12): calm, specific, with one primary action.
  - A character in an empty state should *point toward the action* (look at the "Add" button) rather than sit sadly in the void. Gaze direction is the learning cue.
  - Personalize when you can ("No appointments this week" beats "Nothing here").
  - **Anti-pattern:** a whimsical illustration with no action, or a "nothing here" message shown while data is still loading.
- **Sources:**
  - Kaplan, K. (2021). Designing empty states in complex applications: 3 guidelines. Nielsen Norman Group. https://www.nngroup.com/articles/empty-state-interface-design/

### 23. Faces trigger fast, automatic emotional responses, so expressions must be earned
- **Finding:** Dimberg, Thunberg & Elmehed (2000) showed that even 30 ms masked exposures to happy or angry faces, too brief to be consciously seen, evoked matching facial-muscle responses (EMG). Emotional expressions are processed fast and automatically. The CASA paradigm (finding 10) shows people apply social rules to computers given minimal social cues.
- **Evidence:** Strong for automatic facial responses. Moderate for transfer to stylized UI characters (inferred, not directly tested here).
- **Design translation:**
  - Any face in the UI, even a stylized one, broadcasts emotion at a glance. A smiling mascot on an error screen sends conflicting signals before the text is read.
  - Map character expressions only to real system states (listening, working, success, failure) so automatic responses align with the truth.
  - Neutral attentiveness is a valid default. Not every frame needs an emotion.
  - **Anti-pattern:** a permanently happy face (the "happy eyes" problem). It signals emotion that has nothing to do with what is happening, and users learn to ignore it.
- **Sources:**
  - Dimberg, U., Thunberg, M., & Elmehed, K. (2000). Unconscious facial reactions to emotional facial expressions. *Psychological Science, 11*(1), 86–89. https://doi.org/10.1111/1467-9280.00221
  - Nass, Steuer & Tauber (1994), above.

---

## Timing reference table

| Threshold | What it means for a moment | Source | Confidence |
|---|---|---|---|
| 10–20 ms | Length of a good key-click haptic. Actuators can ring 20–50 ms longer. | Android haptics principles | Practitioner |
| ~17 ms | Visual complexity and prototypicality already shape aesthetic judgment | Tuch et al. 2012 | Strong |
| 30 ms | Masked emotional faces still evoke matching facial-muscle responses | Dimberg et al. 2000 | Strong |
| 50 ms | Visual-appeal judgment forms; correlates with 500 ms ratings | Lindgaard et al. 2006 | Strong |
| ~100 ms | Perceptual cycle. Events within it fuse, so feedback here feels caused and instant. | Card, Moran & Newell 1983; Nielsen 1993 | Strong |
| ~400 ms | Productivity rises sharply below this system response time | Doherty & Thadani 1982 (secondary) | Moderate |
| 1 s | Flow of thought kept. Show no loader below this; show "busy" above it. | Nielsen 1993; NN/g 2023 | Strong / Practitioner |
| ~2 s | Conversational flow starts to break | Miller 1968 | Moderate |
| 2–10 s | Spinner (single module) or content skeleton (full page) | NN/g 2023 | Practitioner |
| >10 s | Attention lost. Show percent-done plus estimate plus a way to cancel. | Nielsen 1993/2014 | Strong |
| 5.5 s | Duration at which accelerating vs. pausing bar shapes produced perceived differences | Harrison et al. 2007 | Moderate |
| −11% | Perceived duration with backward, decelerating ribbing vs. solid bar | Harrison et al. 2010 | Moderate |
| 20 s in 3 min | A break this long in a pleasant experience restored enjoyment | Nelson & Meyvis 2008 | Moderate |
| Last ~30 s | A milder ending improved the memory of the whole episode | Kahneman et al. 1993 | Strong |

Rule of thumb from the table: acknowledge user input within 100 ms, keep feedback animations shorter than the work they represent, and never let celebration delay the next action past 1 s.

---

## Gaps / contested points

- **Skeleton screens.** Popular advice exceeds the evidence. Studies are small and conflict (Mejtoft 2018 vs. Viget 2017). Treat skeletons as layout prediction, not as a speed trick.
- **Zeigarnik effect.** The memory claim failed to generalize in the 2025 meta-analysis, while resumption (Ovsiankina) holds. Many UX "laws" sites still state the memory version.
- **Humor in errors.** No solid controlled study was found, so guidance rests on practitioner reasoning and cultural caution.
- **The 400 ms Doherty threshold** is mostly known through secondary sources. Its spelling (Thadani/Thadhani) and exact framing vary, and the primary IBM text was not read.
- **Progress-bar curve details** (Harrison 2007) were read through secondary summaries. The full PDF could not be parsed here, so the exact ranking of curves is not quoted.
- **Labor illusion limits.** The effect requires believable, real work. There is no good data on how quickly repeat users discount staged effort in apps, so the boundary is inferred.
- **Transfer to stylized characters.** Automatic face responses and CASA effects are robust for human faces and computers in general. Direct experiments on cartoon UI mascots in emotional moments are thin.
- **Haptics and sound** rest heavily on platform guidelines and older lab studies. Long-term habituation to a specific app's sounds or haptics over weeks is largely unstudied.
- **Peak-end in software.** The clinical and lab evidence is strong, but published controlled tests of peak-end manipulations in app flows are scarce. Application is by analogy.
- **Celebration frequency.** No study was found that gives an optimal frequency for success animations. The hedonic-adaptation and interruption findings support rationing, but give no number.
- **Not verified with full text:** Osuna 1985 (pages), Nelson & Meyvis 2008 DOI, and the Kyhn & Clausen thesis (authorship and details). Treat these as lower confidence.
