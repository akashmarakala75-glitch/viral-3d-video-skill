# From locked frames to an edit master

## Image department

For each requested image output a standalone prompt with the actual locked identity phrase, set landmarks, shot ID, intended use, composition, light direction, material response and aspect or crop. Expand IDs in prompts sent to tools: a model cannot see the project's ledger. Name approved, accessible input images separately; don't pretend a placeholder is an attached image.

- **Character sheet:** same single character at equal scale, neutral front, profile, back and three-quarter views; plain backdrop, consistent diffuse light. Produce a separate expression and pose sheet with unchanged costume. If multi-panel consistency fails, generate one angle per image from the approved hero frame.
- **Environment plate:** empty set, fixed anchor landmarks, scale cue, design materials, lighting key, lens height, clear acting space. Render a reverse angle from the same floor plan.
- **Shot/angle/pose/key moment:** pin entry pose, screen side, gaze and prop contact. Change only the target camera or pose variable. Generate the reveal and landing poses before expensive motion attempts. Keep in-image text out; add typography in the edit.

## Model adaptation (Veo, Kling, Runway, Sora, or another provider)

Identify exact model/version, UI versus API, and accessible controls. Consult current official documentation or the visible settings for that version; note source and date for version-specific claims. For each selected model provide a filled capability card: text/image input; reference count and type; first/last-frame support; duration choices; aspect and native resolution; audio/lip sync; availability, permissions and unknowns. No universal durations or integration assumptions. If unspecified, give portable prose plus a concise adapter, not invented API fields.

| Observed capability or limit | Adapt the handoff |
| --- | --- |
| Image-to-video available | Use the approved start image as input; prioritize motion in prose. Attach an end image only if supported. |
| Text-only or no identity reference | Repeat the full cast and set lock; simplify the frame, test drift, and review before accepting. |
| Requested shot longer than supported | Divide at motivated edit points. Use the prior approved endpoint where possible; assemble and trim in editor. If fixed clips are longer, generate handles rather than stretching dialogue. |
| No native vertical mode | Frame with crop guides and headroom; crop in the edit or choose an alternative after a framing test. Label native vs master resolution. |
| Missing audio or lip sync | Record dialogue first for timing; create a separate licensed voice track and align mouth cues in post. Don't promise sample-accurate dialogue from text alone. |

**Motion prompt per shot:** `shot ID; requested duration + aspect; locked cast/set; exact start frame; timed subject action, weight/feet/hands; gaze, face and mouth beats; listener's separate movement; framing and camera path; environmental motion; key light and shadow continuity; exact end frame and cut handles; audio intent or separate post track`. Include only supported controls in the execution settings. Avoid conflicting camera instructions. Unavailable controls become artistic notes or editor tasks.

API generation requires an actual documented connector or SDK, a user-authorized account, suitable model/region access, securely configured credentials, permitted reference assets and cost approval. Do not request pasted secrets or transmit private references without authorization. If missing, deliver copy-ready prompts and manual import/export steps. Track job/output status only from real results.

## Caption timing and runtime checks

- Use the narration take that goes into the final mix. For a Windows System.Speech workflow using SpeakProgress, explicitly request 16 kHz, 16-bit mono PCM for synthesis and confirm event positions against that WAV before resampling. For other engines use their documented time base. Subtract leading trims, account for speed changes, then add the clip's edit offset. Ordinary resampling preserves elapsed seconds. If drift grows through a line, fix the time base or realign to the final voice stem; do not squeeze every late word against the cut.
- Before rendering each format, verify every spoken word appears once in the ordered caption phrases. For each cue require `speech_start <= word_start < word_end <= speech_end`, with speech inside its assigned scene. Never overlap successive highlights; use `start <= t < end` and leave pauses inactive. Build phrase bounds from their actual words. If speech intentionally crosses a cut, split or carry the caption track explicitly rather than dropping the line ending.
- For the default Reel, check both the frame budget and the muxed runtime against 60 seconds. Trim excess lead-ins, holds or outro padding first. If the spoken script itself cannot fit, revise it before recording; never cut off dialogue or its last highlight to meet the limit.
- Decode the entire staged export, including intended audio, before replacing the previous master. Spot-check both sides of a highlight change and the last spoken word before a cut in each aspect ratio. Check with sound against final narration when possible; distinguish timeline checks and sampled frames from listening verification.

## Sound, CapCut and export

Build a cue sheet with shot ID, time, exact dialogue/optional narrator text, voice and intention, stress or pause, SFX onset, ambience and music change. For a scene that plays better without VO, state “no VO”. Music: specify tempo, instrumentation, emotional pivot and licensed/original source requirement; duck under speech. Use separate tracks for speech, Foley, room tone and music. Sync contacts on action frames and cut on breaths where appropriate.

In CapCut or equivalent: set master aspect, resolution and frame rate; import approved assets; lay shots on V1 against the guide dialogue; trim handles or use a match cut at the listed time; put captions on a separate layer. For narrated Reels and YouTube masters, center bold white sans-serif words with a dark outline in the lower safe area. No speaker name, colored badge, or background box by default. Show a stable phrase (usually two or three words). Obtain per-word start and end times from the final dialogue recording using word alignment or manual waveform review, not equal divisions of the phrase. During each word, change only that word's fill to a contrasting accent (default warm yellow); retain the dark outline. Return it to white at its end, leave no active word during pauses, and keep the text positions fixed. If the editor has only phrase-level cues, duplicate the identical phrase at word boundaries with the appropriate word styled in each segment. Preview at normal speed with sound and check quick words and pauses after the final edit. Keep faces and hand actions clear, preview against platform controls, and adjust placement if needed. Follow an explicitly requested accessibility or subtitle format instead. Add only motivated effects, match exposure across cuts, balance voices, then listen on headphones and a phone speaker. Recheck total runtime after final audio. For a render, export a persistent H.264 MP4 with AAC if audio is intended, verify decode, dimensions, duration and expected audio, then link the actual file. Do not call a localhost studio or an export button the deliverable.
