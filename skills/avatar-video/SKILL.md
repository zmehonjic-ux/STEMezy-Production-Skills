---
name: avatar-video
description: Plan, animate and review short educational videos with an approved 3D presenter, timed narration and captions.
---

# Avatar-led educational video

## Inputs and scope

A teaching objective, reviewed script, approved character and voice, intended output format, and available scene, audio and rendering tools. Keep the established visual identity. Use only approved assets and voices. Work on a copy of the project, preserve source files, and obtain permission before uploading private material, publishing or spending credits.

## Production sequence

1. Define a single question with an observable answer. Identify the moment when learners can make a prediction. Verify factual claims and figures before recording.
2. Read the script aloud. Spell out ambiguous symbols in narration, but retain conventional mathematical notation on screen. Approve voice and wording before a full render. Compare speech against the script using transcription and a human listening check; machine transcription alone cannot establish pronunciation quality.
3. Make a shot list keyed to the recorded voice. Record start, end, line, key word, gaze target, gesture, label or caption and expected model state. Name a part only when it is visible. For bilingual versions, synchronize line boundaries to share the visual render when feasible, while keeping text and audio as separate layers.
4. Animate poses against actual scene coordinates. Check the projected pointing target in the camera, avoid occlusion and contact errors, and return to neutral at the end of each turn. Check clothing and geometry while moving, not just in a rest pose.
5. Map mouth cues to the recording. If using phonetic cue tools, blend adjacent cues over two or three frames and verify speech, silence and speaker transitions. A listening character does not mouth the other speaker's words.
6. Render a small proof with voice before committing to the full render. Verify framing, labels, mathematical signs, timing and accessibility at mobile size; correct errors at this stage.
7. Render and assemble only after proof approval. Check final frame count, audio/video duration, isolated bad frames, visual sharpness and intelligibility. Retain separate editable scene, timings, captions and render settings.
8. Deliver a separate review/export file and a short QA note. State what was simplified, any checks not performed, and what needs human listening or review.

## Mechanism explanations

- Hook in the first two seconds with an image and a question, not a greeting.
- Follow one concrete example: question, likely misconception, two to four causal steps, observable answer.
- Budget narration at approximately 2.3–2.5 words per second and adjust for clarity. Use short sentences.
- A new visual every 2–4 seconds is often effective, with the causal mechanism held longer. Let the presenter open and close, then give the mechanism the screen.
- Choose one view technique per shot: cutaway, translucent shell, exploded view, slow motion or a visualized flow.
- Use color consistently for function and meaning; do not rely on color alone. Label only what the learner needs, with leader lines that avoid faces and important parts.
- In a 1080 × 1920 master, a conservative starting layout is text and key objects 100 px from the sides, between y = 220 and y = 1500. Inspect the actual platform preview because overlays can change.
- Keep captions timed to the speech. Validate the direction, ratio and contact of moving parts as well as the image.

## Mathematics

Use a reliable mathematical typesetting system. Test fraction bars, minus signs, exponents and readability at a 360-pixel-wide preview. Keep symbols and colors consistent from step to step. Verify every worked example and never reuse confidential assessment items. When showing multiple solutions, choose wording that cannot be mistaken for a mixed number. Prefer a stable starting and ending frame when consecutive clips must join.

## Tooling and acceptance

Suitable tools include Blender and Python for scene control, FFmpeg for assembly and inspection, and optional local speech transcription or phonetic cue tools. Tool availability and licenses must be verified before use. The documentation is tool-independent; no binaries, rigs, voices or third-party scripts are included.

A final is not accepted until factual correctness, narrative timing, motion, camera framing, readable labels, intelligible authorized narration, and export integrity are checked or explicitly marked unverified.
