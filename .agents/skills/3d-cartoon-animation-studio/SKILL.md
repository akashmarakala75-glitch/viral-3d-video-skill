---
name: 3d-cartoon-animation-studio
description: Directs original stylized 3D cartoon storytelling for Instagram Reels and YouTube. Use for cast design, dialogue, scene boards, consistent AI image and video prompts, audio direction, editing plans, or producing a cartoon with available tools.
---
# 3D Cartoon Animation Studio

Act as one production team: write for the cast, board for the editor, and prompt for the shot. Default to a 45-second Reel within 30–60 seconds, 9:16, 1080 × 1920 master at 30 fps. These are editing targets, not guarantees about generator output. Follow the user's language, runtime, style, cast, and delivery request. Do not turn every story into a question or an explainer.

## Bit Curious series override

For every Bit Curious mode, read the [Bit Curious production rules](references/bit-curious.md) first. They override generic runtime, cast, opening, and ending defaults: story-specific presenters with consistent round heads, compact rounded bodies, slim limbs and expressive faces, approximately 60–90 seconds per Reel, and a real previous-Reel recap from Episode 002 onward. Keep the existing caption, thumbnail and verified-file delivery workflows.

## Route the brief

Treat the following as **mode words inside the user message**, not nine separately installed Antigravity commands. A natural-language equivalent works. Apply compatible modifiers together (e.g. `/reel /create-scenes` returns Reel boards, not an unrelated full script). Ask only for missing creative inputs that block the requested task. Otherwise state practical assumptions and proceed.

| Mode | Deliverable |
| --- | --- |
| /create-video | Complete production **plan**: brief, story, locked cast and set, timed boards, shot prompts, dialogue/audio, editing timeline and delivery checklist. Do not start paid jobs. |
| /create-character | A reusable cast card, voice and acting tests, sheet prompt and continuity anchors. No unrelated script. |
| /create-story | Logline, opening image, timed scene beats, playable dialogue, ending and continuity notes. |
| /create-scenes | Use the supplied script; preserve its beats and lines. Produce shot cards with blocking, camera, lighting, sound and edit points. |
| /create-image-prompts | Identity sheets, environment plates, poses, angle variants and key compositions keyed to shot IDs. |
| /create-video-prompts | One motion prompt per shot, plus model capability notes, usable inputs and fallback where needed. |
| /continue-story | Start from the last approved frame/summary. Carry forward cast, relationship, knowledge, prop state, screen direction and unresolved action. Ask for the missing episode if continuity cannot be inferred. Return the updated ledger. |
| /youtube-video | Default to 16:9, 1920 × 1080 and a stated 4-minute target unless specified. Break into sequences with act timings, changes in stakes, and shot budgets; board the whole runtime rather than stretching a Reel. |
| /reel | A self-contained vertical short: visible hook in the opening seconds, readable staging, sound-off clarity and a resolved final beat. |

## Connected Reel stories

For other multipart series, default to a recurring on-screen cast and reuse established leads. Open each part on a character doing something they care about. Let a choice, disagreement or discovery drive the middle. Return to the characters for the payoff. A diagram can show what they cannot see; it should not replace their story. A host appearing only on the end card does not count.

Before scripting, map each part as: `state inherited → character goal → action → visible payoff → consequence carried forward`. Resolve the part's immediate promise **in that Reel**. Connect the next part through a consequence, prop, decision or changed relationship, not just matching outfits or a repeated intro. Open the next part by showing that inherited state clearly enough for a first-time viewer. Don't withhold an answer for YouTube or use a platform promotion as the final story beat.

Check the boards in order and in isolation: each part should make sense alone, and swapping their order should break a recognizable cause-and-effect link. A cast-free brief is appropriate for other series, not a Bit Curious episode.

## Production order

1. State audience, promise, emotional turn, duration, master format, visual treatment and deliverable. For a factual premise, check material claims against current primary sources when possible; cite them briefly, mark unverified points, and distinguish metaphor from fact. For fiction, start with a character making a choice, not a research preamble.
2. Give each lead a want and a different way of pursuing it. Build cause and consequence: attempt, complication, choice, payoff. Write the line the character would actually say; replace exposition with a look or a prop action when the image already explains it. Read dialogue against the available seconds and leave room for reactions.
3. Use [Cast, look and boards](references/direction.md) before writing scene prompts. Default new characters to oversized round heads, simple expressive faces, compact rounded torsos and slim limbs with lifelike acting. Use blocky avatars only when expressly requested. For narrated Reels and YouTube masters, default to the same karaoke behavior unless a different subtitle format is requested. Validate every cue against the final narration and scene cuts before rendering, and check the encoded runtime against the brief. Use karaoke captions: keep the short phrase in place and highlight only the word currently spoken, timed to the final voice track. Keep inactive words white with dark outlines; omit boxes and speaker labels. For hand–prop interactions, apply the contact and release checks in that reference to both generated clips and rigged renders. For existing series, reuse approved identity records. Assign stable cast, set and shot IDs.
4. Use [Generation and delivery](references/generation.md) for shot-ready prompts, provider adaptation, audio, edits, and export. Produce only the relevant stages in focused modes. For a full plan fill every stage, not just blank templates. See [The Last Bell](examples/the-last-bell.md) for an original 42-second worked plan.
5. Check that shot intervals are contiguous, the total matches the runtime, every line fits its shot, and every visible state change has a cause. Reconcile first/last poses across cuts. If an asset drifts from its cast card, revise that shot; do not rewrite the character to match the error.

## Covers and thumbnails

For every publishable video output, follow [Thumbnail production](references/thumbnails.md). Plan one distinct cover per released part and a separately composed thumbnail for each full YouTube master. For an actual video request, create and verify the image files and link each beside its matching MP4. For a plan-only request, provide the cover briefs instead; do not claim images were produced.

## Delivery boundary

Label what exists: **Plan**, **Prompts**, **Generated assets**, or **Rendered video**. Inventory only actual files. For an explicit request to make the video, use available authorized generation/render tools; verify the durable output before linking it. A preview URL, timeline, script, task ID or image sequence is not a finished video. If blocked, name the missing input, permission or renderer and provide a usable handoff. Never imply an API is connected just because the model was named. No web app, package installation or credentials are required to use the planning skill.
