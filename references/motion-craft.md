# Motion craft for living interfaces

How to turn a behavior idea into motion that reads as intentional. The twelve principles in Thomas and Johnston's *The Illusion of Life* were made to sell drawn characters as real. Not all of them belong in every interface: squash and stretch on a modal is silly. Apply the full set when there is a **character or an element with its own will**; for plain interface transitions, keep only timing, easing, arcs, and follow-through.

## Contents

- The beat structure
- Principles applied to characters
- Stylization consistency
- Interface timing and easing
- Idle behavior
- Variation systems
- Gesture-driven characters
- Haptics and sound in the beat
- Reduced motion
- Sources

## The beat structure

Most living behavior fits five beats. Write them down before animating:

1. **Forethought** (150–400 ms): the character registers the trigger. Glance or turn toward the target, a small lean or weight shift, a squash before a jump. This is what makes the action look decided rather than sudden (Takayama, Dooley & Ju 2011).
2. **Action**: the move itself, on an arc, with the body aligned to its direction of travel (Tremoulet & Feldman 2000). Speed changes carry intent: quick start and slow finish read eager; slow start and quick finish read reluctant.
3. **Reaction to the outcome**: differ by result. A small satisfied settle when it worked, a brief "hm" and redirect when it did not. The same bounce for every outcome erases the sense of thought.
4. **Settle**: follow-through and a clear stop. Parts that lag (head, antenna, wings) overshoot slightly and come back. A response that never settles hides the user's agency (Sloan, Jones & Kelso 2023).
5. **Visible waiting**: a ready pose that invites the next action. Turn-taking is part of the behavior.

Skip beats when the moment is small; never skip the settle.

## Principles applied to characters

- **Anticipation**: a small move in the opposite direction before a big one (crouch before leaping home). Roughly a third of the main move's duration, capped near 200 ms in an interface.
- **Squash and stretch**: stretch along the direction of fast travel, squash on landing or impact, keep volume constant. Stay within 5–15 %. More reads as jelly and breaks hard, mechanical characters.
- **Follow-through and overlapping action**: parts stop at different times. If everything stops on the same frame, it looks dead.
- **Secondary action**: a small supporting move (eyes narrow while flying fast; head turns before the body). It must never compete with the main action.
- **Slow in and slow out**: ease into and out of poses, except where an impact should feel sudden.
- **Arcs**: living things move on curves. Give thrown or returning elements a gentle arc. When the character heads to one of several similar targets, arc away from the neighbors early so the user knows which one it means (Dragan, Lee & Srinivasa 2013).
- **Timing and spacing**: weight and mood live here. Slowing the same motion by 10–20 % can change "nervous" into "calm".
- **Exaggeration**: on a 40–60 pt character, subtle acting is invisible. Exaggerate angles and positions, not detail.
- **Staging**: one idea at a time. Do not stack fear, joy, and attention in the same second.
- **Appeal**: comes from clarity and consistency, not from adding cute features.

## Stylization consistency

Pick one level of stylization and keep every channel at it: shape, texture, eye rendering, motion fidelity, sound, voice. Perceptual mismatch (realistic eyes on a cartoon body, motion-captured micro-movement on a toy) is the best-supported road into the uncanny valley (Kätsyri et al. 2015). Stylized characters need stylized, animated motion. Keep to the product's existing drawing language (pixel, flat, line, 3D): an element drawn in a new style reads as pasted-on.

## Interface timing and easing

| Situation | Duration |
|---|---|
| Response to direct touch starts | 0–100 ms |
| Small element enters, popover | ~150 ms |
| Medium transition (sheet, card) | 200–300 ms |
| Large screen transition | 300–500 ms |
| Character scene (celebration, settling) | 400–1200 ms, never blocking input |

Exits are a little shorter than entrances. Entering elements ease out (fast then slow); leaving elements ease in. Springs feel physical; in calm or institutional products keep damping high, because bouncy springs read childish. Hand gesture velocity to the spring on release, or the element snaps like a sticker.

Physics-perfect motion reads as an object. The life is in small deliberate deviations: starting by itself, a bounce that decays less than physics predicts, rising against gravity (Parovel 2023). Use them on purpose and sparingly.

## Idle behavior

A fully frozen character reads as crashed; a constant loop tires the eye, competes with content, and drains the battery.

- **Sparse**: one small micro-action every 4–12 s.
- **Jittered**: draw each interval at random; a fixed period is noticed at once and feels mechanical.
- **A small family**: 3–5 micro-actions (blink, glance around, breathe, settle posture), weighted random, no immediate repeats, cooldowns per action.
- **A floor of breath**: a very low-amplitude scale or bob near resting breathing rate keeps it alive between actions (Terzioglu, Mutlu & Şahin 2020). Avoid sustained sway near 0.2 Hz for vestibular comfort (see `accessibility.md`).
- **Context-aware**: calm while the user reads, types, or scrolls; a little more alert when the user pauses or returns. Freeze idle entirely during focused tasks.
- **Sleep**: after a long quiet period, settle into a sleep pose and stop rendering. Wake on interaction. Sleep also explains silence, so users do not read it as rejection.
- **Cheap**: render only while something moves. Pause offscreen, in the background, and on covered screens (see `platform-notes.md`).
- **Within WCAG 2.2.2**: auto-playing motion that runs longer than 5 s next to other content needs a way to stop; settling into a still pose satisfies the spirit.

Cozmo's "emotion engine" is a useful model at any scale: keep a few internal states (bored, curious, startled, attached), let events push them, and choose behaviors from the current state. A small version: "time since the user last interacted" and "distance from home" already give you meaningful, non-repeating idle.

## Variation systems

- Author each reaction as a **family of 2–6 variants** (timing, amplitude, secondary action) and choose with recency avoidance.
- **Scale the response to the input**: drag speed, throw distance, number of shakes. This creates variety with no extra assets and strengthens contingency.
- **Drive change from state and history, not only dice**: a character that has helped many times greets a little more warmly. Change with memory reads as relationship; random change reads as noise.
- **Keep rare variants rare** (5–10 %, or once a session). Scarcity protects them from habituation.
- **Shorten on repeat**: full scene the first time, a brief version afterwards.
- **Vary the expression, never the outcome**: unpredictability raises perceived mind (Waytz et al. 2010), but the result and the path to the goal must stay predictable (Dragan et al. 2013).
- **Let predictability win when it matters**: many autistic users prefer the same response to the same event (see `accessibility.md`). Keep variation in small details, keep the meaning and the shape of each reaction stable, and turn variation off under reduced motion or a calm setting.

## Gesture-driven characters

When the user drags a character:

- Follow the finger with a slight lag (spring), so it feels like a body, not a cursor.
- Let it look at the finger, or where it is being taken. Tilt with acceleration.
- Respond to velocity: a fling is a different event from a careful drop.
- On release, carry the gesture's velocity into the next motion.
- Give it a will: it may want to return home, resist briefly, glance back at where it came from.
- Keep scroll and system gestures working; the character must never trap the user's finger.

## Haptics and sound in the beat

- Start haptics and sound on the same frame as the visual contact (landing, impact, completion); separated, they feel late.
- Map haptic type to physics: light for touch, rigid for impact, a success pattern for completion.
- Reserve them for meaningful beats, not every frame of motion.
- Respect the silent switch and system haptic settings; provide an in-app off switch.

## Reduced motion

Reduce means replace, not remove. Travel becomes a fade; springs become an instant change with a short cross-fade; idle loops become a still pose; each state keeps a distinct static pose and a text label for screen readers. Check the setting live, not once at startup. Platform APIs are in `platform-notes.md`; the rationale is in `accessibility.md`.

## Sources

- Thomas, F., & Johnston, O. (1981). *The Illusion of Life: Disney Animation*. Abbeville Press.
- Lasseter, J. (1987). Principles of traditional animation applied to 3D computer animation. *SIGGRAPH '87*. https://doi.org/10.1145/37402.37407
- Takayama, L., Dooley, D., & Ju, W. (2011). Expressing thought: Improving robot readability with animation principles. *HRI '11*. https://doi.org/10.1145/1957656.1957674
- Dragan, A. D., Lee, K. C. T., & Srinivasa, S. S. (2013). Legibility and predictability of robot motion. *HRI '13*. https://doi.org/10.1109/HRI.2013.6483603
- Tremoulet, P. D., & Feldman, J. (2000). Perception of animacy from the motion of a single object. *Perception*, 29(8). https://doi.org/10.1068/p3101
- Parovel, G. (2023). Perceiving animacy from kinematics. *Frontiers in Psychology*, 14. https://doi.org/10.3389/fpsyg.2023.1167809
- Sloan, A. T., Jones, N. A., & Kelso, J. A. S. (2023). Meaning from movement and stillness. *PNAS*, 120(39). https://doi.org/10.1073/pnas.2306732120
- Terzioglu, Y., Mutlu, B., & Şahin, E. (2020). Designing social cues for collaborative robots. *HRI '20*. https://doi.org/10.1145/3319502.3374829
- Kätsyri, J., et al. (2015). A review of empirical evidence on different uncanny valley hypotheses. *Frontiers in Psychology*, 6. https://doi.org/10.3389/fpsyg.2015.00390
- Waytz, A., et al. (2010). Making sense by making sentient. *JPSP*, 99(3). https://doi.org/10.1037/a0020240
- Material Design, duration and easing: https://m1.material.io/motion/duration-easing.html
- Atlassian, applying motion: https://atlassian.design/foundations/motion/applying-motion
- Ribeiro, T., & Paiva, A. (2012). The illusion of robotic life. *HRI '12*. https://doi.org/10.1145/2157689.2157814
- A critical view of applying Disney's principles to UI: https://medium.com/ux-in-motion/ui-animation-principles-disney-is-dead-8bf6c66207f9
