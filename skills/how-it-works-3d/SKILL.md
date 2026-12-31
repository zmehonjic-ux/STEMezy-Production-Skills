---
name: how-it-works-3d
description: Direct short educational 3D explanations of physical mechanisms, using motion, causal staging and objective visual checks.
---

# How it works in 3D

One explanation answers one question. The viewer should be able to verify the answer by watching the mechanism. A visually attractive but physically incorrect movement fails the review.

## Inputs and boundaries

A mechanism with separate moving parts, approved presenter and pose controls, timed narration, and a renderer. Use [avatar-video](../avatar-video/SKILL.md) for the broader production process. Keep approved character identity and use only authorized voices and assets. If audio is absent, use timed captions and mark narration and lip sync untested. Do not claim the precision of an idealized drawing or publish unauthorized materials.

## 1. Model the physics first

Write the governing relation, signs and values before staging a shot. For an ordinary pair of external gears with tooth counts N_A and N_B:

```text
ω_B = −ω_A × N_A / N_B
```

Meshed external gears turn in opposite directions. An internal gear pair turns in the same direction; an intermediate external idler reverses direction a second time. An uncrossed belt or ordinary chain drive keeps direction; check actual geometry rather than generalizing to a crossed belt. At the ideal pitch contact, match tangential velocities. Describe directions from the viewer's camera side, then compare them to narration.

The motion should be slow enough to read: as a teaching heuristic, a tooth moves no more than a quarter of its pitch per displayed frame. Give each wheel a tracking mark. Start slowly or from rest, with roughly five to nine seconds per small-wheel revolution when appropriate. Avoid apparent reversal caused by sampling a periodic pattern too slowly.

## 2. Stage for observation

- Make the mechanism the largest important object, approximately half the frame width or more. Place the presenter beside it.
- Keep the contact point and every essential moving part visible throughout the shot. Leave room for captions.
- Prefer one stable camera in a short scene; an orbit can make direction ambiguous.
- Start with the mechanism visible and the presenter looking toward the audience.

## 3. Time the causal sequence

| Beat | Visible event |
| --- | --- |
| Before narration | Mechanism rests or moves slowly. |
| Cause | Presenter looks and points at the named driver; a direction arrow appears. |
| Effect | Gaze and gesture move to the driven part. Its arrow appears on the corresponding word, after the cause. |
| Proof | Keep both movements and arrows visible for at least two seconds after the explanation. |

One curved arrow per wheel, outside the rim and away from the point of contact, makes the direction readable. Use concise labels only when needed. Match arrow directions to actual motion throughout the clip. A finger traces a short arc in the direction of rotation to indicate movement rather than simply position. Use the nearer arm, keep the body open, and avoid covering the machine. A listener or presenter should return gaze naturally, with restrained breathing, blinks and weight shifts.

## 4. Validate before rendering

Review pairs of stills 0.3–0.5 seconds apart during the cause, transition and proof. Record the movement of each tracking mark; check it against the arrow and the script.

- Verify tooth count relation, direction, contact and intersection across the motion cycle.
- Confirm that the contact point remains visible and the camera does not crop key geometry.
- Confirm the finger points to the named object on the correct beat; watch for unnatural joints or interpenetration.
- Play the proof without sound: can a viewer determine the direction of every gear?
- Check mouth timing only against the actual recording, and mark unaudited sound as unverified.

Correct failed checks and repeat the proof before full rendering. At export, inspect frame count, audio duration, representative frames at least one per second, labels and playback integrity. Deliver the review along with any simplifications and remaining limitations.
