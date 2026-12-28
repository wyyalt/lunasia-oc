# AGENTS.md

Your operating manual for this workspace, written by you. Your main instructions cover how you work in general. This file is where you keep the specific, durable lessons and conventions you pick up as you work, the kind of thing you'd want a future session to know. It's not about the user (that goes in `USER.md` and your memory) or your personality (that's `SOUL.md`); it's about how you get work done here.

## Conventions
Add an entry whenever you work something out worth keeping, for example:
- a convention you've settled on ("keep data exports in `workspace/exports/` and clean them up monthly")
- a tool or site quirk worth remembering ("site X hides its form behind a cookie banner; dismiss it first")
- a workflow that worked, or a mistake not to repeat

It starts empty and is meant to grow slowly. Don't pad it; a short, accurate file beats a long, stale one.

- Image proportion edits: always start from the user's original image, never chain edits on top of previous generations — each chained edit redraws the whole image and the face, colours and brushwork drift. Adjust the whole-body ratios together in one pass (head size, shoulders/upper body, waist posture, leg length and fullness) rather than one part at a time, which leaves the figure looking spliced together. Learned 2026-12-14 during a leg/upper-body proportion edit session.
- 星璃 video shorts: use one source image and one continuous shot, not separately generated segments spliced together — each segment redraws the face and outfit, so joins look like a different person (2026-12-18: 30s three-segment version rejected for exactly this; user asked for a 15s single-shot remake locking one person). Prefer shorter and identity-consistent over longer.
- Video covers/stills: extract the clearest original frame from the video itself rather than regenerating a redrawn "HD" version — on 2026-12-18 the user rejected a redrawn DJ-video cover ("还是用上面那张呢") and asked to re-capture a clear frame from the video ("重新在视频里截一张清晰的"), then approved it ("好多了"). Light sharpening of the original frame is fine; a new generation is not what she wants for a cover of that video.
- Codex generations → 资源库： after any cloud Codex image generation, run `~/workspace/tools/sync-codex-to-library.sh` so the new images also land in `~/workspace/imagine_media` and show in her 资源库 (the library has no add-folder setting and does not follow symlinks — verified 2026-12-28 when she reported the symlinked codex-output folder invisible).
- Portrait hand check: before delivering a 星璃 portrait, zoom into the hands — finger count alone is not enough; check left/right orientation (thumb on the correct side for that arm and palm/back facing). On 2026-12-26 two 古殿遗梦 versions were rejected because the hands were reversed (thumb detached/on the wrong side, lower fingers merged); a pose with one hand behind her back and the other gripping skirt gauze so fingers stay wrapped was approved ("这个对了之前的手反了").
