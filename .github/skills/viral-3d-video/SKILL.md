---
name: viral-3d-video
description: Plan and produce original 3D videos across genres and aspect ratios. Use for video ideas, hooks, timed scripts, storyboards, recurring-cast dialogue episodes, AI video prompts, Blender animation scripts, and seamless loops across topics.
---

# Original 3D videos

Start from the user's topic, audience, language, duration, and tool. For an unspecified one-off, use a 12-second, 9:16, dialogue-free Blender short. For a full episode or recurring-cast story, use the episode guidance below instead. If the user requests ideas only, give three distinct premises and stop. If they request production, choose a premise and complete the requested deliverables without waiting for approval.

Choose the format before writing the shots. Follow the user's brief even if it calls for a longer film, landscape framing, dialogue, or no story at all. Do not turn a topic into a question by default. These are examples, not a fixed menu:

| Format | How to structure it |
| --- | --- |
| Character story, comedy, or silent skit | Give the character a goal; show an attempt, a consequence, and a reaction. |
| Cinematic scene, trailer, or fantasy | Establish a place or mood, build toward a striking image, then hold or cut. |
| Product film or ad | Show the object in use, demonstrate one benefit, finish on a clear product shot. |
| Tutorial, explainer, or documentary | Show a process or follow events in order. Use a question only when it helps. Distinguish facts from visual metaphors. |
| Dance, music visualizer, or montage | Time movement, lighting, and cuts to musical phrases. No narrator or plot required. |
| Satisfying loop or abstract motion | Build around a repeatable transformation; match the last movement to the first. |

Use references for broad techniques, not copied characters, scripts, or shots.
1. Build a timed shot list around the chosen format. For each beat specify time, visible action, framing, on-screen text if needed, and sound cue. Make the story readable on mute.
2. For AI video, define a continuity card (subject shape, colors, scale, setting, light direction). Repeat its concrete details in every shot prompt. Specify one main action, camera movement, duration, and end pose for the next cut. Keep captions out of generated imagery and add them in the edit.
3. For Blender production, supply runnable Python for the requested Blender version. Use a fresh scene, built-in shapes and materials by default, explicit camera and lighting, and keyframed motion. Warn before clearing a scene. Set the requested aspect ratio and resolution, frame rate, frame range, and output path. Include preview and final render steps; never claim a render succeeded unless verified.
4. For loops, match framing, position and direction of motion across the cut; avoid rendering a duplicate endpoint. End with a phone-size preview checklist: first-frame clarity, silhouette, caption margins, timing, and loop seam. When audience testing is requested, suggest two openings appropriate to the format; do not promise virality.

## Deliver the video file

Treat “make/create a video” as a request for a playable file unless the user asks only for ideas, code, or a preview. Use the available renderer or the studio's export action and wait for encoding to finish. Save the actual media in a persistent output folder. Prefer H.264 MP4 with AAC if audio is intended. A localhost studio URL, canvas preview, script, or export button is not a finished video. Verify the saved file decodes, has the requested duration and dimensions, and includes the intended audio. Link or attach the verified file first; preview links and sources are optional extras. If export fails or no renderer is available, state that no new video was produced and give the specific blocker; never substitute an old episode or relabel a preview as an export.

## Character-led animation

When a brief calls for a recurring cartoon cast, design original silhouettes before writing the prompts. A useful option is a large rounded head, simple graphic eyes and brows, a compact colored torso, and thin jointed limbs against a dimensional set. Give each lead a different silhouette, palette, and signature prop. Keep facial features legible at phone size; light faces softly and ground feet with contact shadows.

Direct acting per beat, not just camera motion. Name who looks where, what triggers the gesture, the anticipation pose, the action, and the held reaction. Let the eyes lead the head turn. Stagger reactions between cast members; do not make everyone move at once. For AI shots reuse the same original model sheet and start/end poses. For Blender, parent facial controls to the head, articulate elbows and knees, and keep planted feet still. Preview one short silent acting test before rendering a longer sequence.

## Recurring-cast episodes

For a full cartoon episode or a series continuation, tell a complete story rather than delivering an acting test. Unless the brief specifies otherwise, plan 60–75 seconds at 1080×1920, 30 fps. Use the user's established cast and previous ending when provided; otherwise create two original leads. Give each a distinct outfit, silhouette, voice rhythm, and goal. Carry their proportions, colors, props, and relative heights across cuts. For dimensional cartoon faces, stage readable eye lines and brow shapes under a consistent key light; don't swap models between shots.

Start with a situation already in motion, not necessarily a question. Let one character's choice force the other to respond. Open on a two-shot so the audience knows where both characters stand. Cut closer when an expression changes the meaning of a line. Use a cutaway to show what dialogue alone cannot, then return to the cast for the consequence. In a mystery this could be a missing prop; in a comedy it might be the result of a bad shortcut. Don't force an explanation, narrator, or loop.

Write the episode as timed beats: time | speaker and line (or silence) | speaker action and listener reaction | framing or cutaway | caption. Time the edit to the recorded or estimated dialogue, allowing pauses for a look or gesture to land. Label captions by speaker as well as color; keep them clear of faces and platform controls. For a silent episode, replace dialogue with visual exchanges rather than adding captions to explain the joke.

Before delivery, check one exchange both with sound (voice, mouth cues, and captions agree) and muted (the listener's reaction still reads). A short test is a preview, not the final episode. If rendering is requested and available, verify the full export's duration, resolution, and intended audio; otherwise label the deliverable as a plan or script.

Example beat map for a one-off: 0–2s a mug rises away from a robot's hand; 2–6s the room floats but its boots stay planted; 6–10s it turns off its magnetic boots; 10–12s it bumps the mug back onto the opening trajectory.
