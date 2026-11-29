# Case study 01: Two sales videos (VSLs) with code-made motion graphics

**Type:** Client work (the client and their footage are kept private, so this covers the process only)
**Shoot date:** 15 Nov 2026
**Deliverables:** 2 VSLs, 16:9, 1920x1080
**Final lengths:** about 3.5-3.8 min (VSL 1) and 2.5-3.8 min (VSL 2, short and long cuts)

## The brief
A talking-head sales video explaining a media platform, in two versions for two audiences. Talking heads alone are boring for 3+ minutes, so every key claim needed a visual on screen.

## Workflow

| Step | What I did | Where Claude helped |
|---|---|---|
| 1. Shoot | 2 setups, 4 camera clips | - |
| 2. Rough cut | Cut the takes in Premiere Pro | - |
| 3. Transcript | Exported subtitles (SRT), then corrected them | Fixed the transcript so the timings could drive the animation |
| 4. Storyboard | One scene per key claim, with timing | Turned the script into a storyboard (HTML + PDF) with stills for each scene |
| 5. Motion graphics | 16 scenes (VSL 1) and 15 scenes (VSL 2), each placed on the exact second the line is spoken | Built every scene as HTML and rendered it frame-accurately at 29.97 fps (HyperFrames: headless Chrome + ffmpeg) |
| 6. Revisions | VSL 1: v1 → v2. VSL 2: v1 → v3 | Changed scenes from notes, re-rendered only the scenes that changed |
| 7. Check in Premiere | Exported check frames of key scenes over the real edit | Compared frames against the storyboard |
| 8. Sound design | 86 sound cues: UI sounds and accents, on two separate stems | Picked real recorded SFX for each cue and placed them on the frame |
| 9. Music | Two licensed tracks (lo-fi, inspiring piano) | - |
| 10. Final export | 4 final files | - |

## What worked
- **Timings from the transcript.** Each animation name holds its timeline position (for example `Stats - TL 02m46s`), so scenes land on the word, not "roughly there."
- **Scenes as code.** A note like "change the color" or "swap that stat" meant editing one scene and re-rendering only that one, not redoing a whole After Effects comp.
- **SFX on separate stems.** UI sounds and accents sat on their own tracks, so the mix could be balanced in Premiere without re-exporting.
- **Check frames before delivery.** Exporting a few frames over the real edit caught layout problems before the client did.

## What I'd do differently
- **Lock the storyboard first.** VSL 2 needed 3 rounds of animation. Most changes could have been settled at the storyboard stage, where they cost almost nothing.
- **Correct the transcript before any timing work.** Corrected SRT files had to be made for both videos. Doing that first saves re-timing later.
- **Make a 9:16 cut-down from the start.** The VSLs are 16:9. Planning short vertical clips from the same scenes would add Reels with almost no extra work.

## Reusable pieces
- [`../templates/shot-list.md`](../templates/shot-list.md): for the shoot
- [`../prompts/claude-prompts.md`](../prompts/claude-prompts.md): prompts 5 (shot list), 7 (motion graphics), 8 (sound) and 9 (final check)

_Next: publish a generic, brand-free version of the scene template so anyone can render their own._
