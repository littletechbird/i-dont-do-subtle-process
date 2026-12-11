# I Don't Do Subtle

Copper hair, a swish of her tail, and a midnight street that can't keep up. Every step Rue takes, the neon gets brighter, the puddles light up, and the whole night tilts a little.

An original song and a vertical (9:16) AI music video by littletechbird, starring the original character **Rue**, a fox-hearted trickster.

## Watch

| What | Link |
|---|---|
| The video (vertical 4K) | https://www.youtube.com/watch?v=A3wQ0_r7NGI |
| X post | https://x.com/littletechbird/status/2126482571618087157 |
| X post (YouTube link) | https://x.com/littletechbird/status/2126482779991076996 |
| Channel | https://www.youtube.com/@littletechbird |

![Official YouTube thumbnail for I Don't Do Subtle](images/thumb-maxresdefault.jpg)

*Official YouTube thumbnail.*


## What shipped

| Item | Value |
|---|---|
| Song | *I Don't Do Subtle* (original, Suno), 3:20 (199.72 s), B♭ major, felt tempo about 132–134, clean fade (silent by 197.25 s) |
| Format | Vertical 9:16. Review 1080×1920, 4,793 frames; 4K 2160×3840, 4,793 frames |
| Picture | 34 shots: 3 high-end hero motion shots, 4 lip-sync close-ups, the rest image-to-video, including 8 re-made "front" fills |
| 4K | Real-ESRGAN animevideov3, audio stream-copied and proven identical |
| Captions | Sidecar SRT/VTT, never burned in |
| Rating | Playful and glowing, nothing explicit |
| Made | November 26–27, 2026 |

## The story and the tone

A dark midnight city, and Rue is the brightest thing in it. She laughs first. She already knows how this ends. She only keeps the midnights that can take it.

**Thesis:** when you look at Rue, her midnight glow gets almost too bright to hold.

**Tone rule:** playful, confident, teasing; never angry, never explicit. The comedy is in the city reacting to her (a street cat covering its eyes).

## Character

**Rue** is an original adult fox-girl: copper hair, fox ears, freckles, rouge cheeks, amber eyes, long legs, a bushy tail, and a glowing outfit that is part of her lore.

**The tail rule (hard):** exactly **one** tail, rooted at the **center of her lower back**. Never at the hip, never at the front, never two. Checked on every still and every clip.

## Method rules

- Stills first; one motion take per approved still.
- Lip sync only on solo lines with her face large and front-facing.
- Characters are *in* the scene: neon on her face, reflections in puddles.
- No stills as footage, no Ken Burns, no freeze pads, no speed changes.

## Pipeline and tools

**song pick → 34-shot vertical plan → stills (tail LOOK) → hero motion → 4 lip-syncs → image-to-video fill → review → shot-16 fix → 4K → post**

| Step | Tool |
|---|---|
| Song | Suno |
| Stills | Higgsfield (nano banana pro) |
| Hero motion | MAGI-2 on Higgsfield (shots 02, 14, 31) |
| Lip sync | Suno's video model (shots 08, 12, 18, 22) |
| Fill | Grok Imagine image-to-video |
| Edit, LOOK | ffmpeg |
| 4K | Real-ESRGAN animevideov3 on a home GPU |

## How it was made

- **Evening:** the plan: 34 vertical shots, four lip-sync close-ups (including her name line), the glow as the light source of every frame.
- **Night:** stills. One still had the tail attached at the front; it was fixed to root from the lower back and every other still was checked for the same fault. Three more still had a hip-side root; they were used only where the crop hides the base.
- **Morning:** motion: heroes, lip-syncs, then fills. Eight fill shots were remade facing front for clearer identity.
- **The last-hour fix:** shot 16 shipped in the first 4K with a right-side tail root. It was reshot, the cut rebuilt with the audio stream-copied, and only that segment re-upscaled and spliced in. The pre-fix 4K was kept beside the new one.

## What broke and how it was fixed

| Problem | Fix |
|---|---|
| Tail rooted at the front or hip; sometimes two tails | "Exactly one tail, center of the lower back, no second tail, none on either hip" in every prompt; LOOK on every shot |
| A tail fault found after the 4K | Reshoot one shot, rebuild with audio stream-copy, re-upscale only that segment, splice at keyframes, keep the old version |
| Near-static intro, a rear camera-ram, a toothy laugh | Trimmed in review |
| Signs inherited from generated plates show odd lettering | Logged as a known nit; no text added on screen |

## Numbers

| Item | Value |
|---|---|
| Shots | 34 |
| Higgsfield credits | 149.5 of a 160 cap |
| Lip sync | 4 close-ups |
| 4K | 2160×3840, 4,793 frames |

## Lessons learned

1. **Anatomy rules belong in the prompt as positives and negatives.** "One tail at the center of the lower back" plus "no second tail, none on the hips" stopped most faults before LOOK.
2. **Fix the molecule, not the world.** One bad shot after the 4K cost one reshoot and one re-upscaled segment, not a new master.
3. **Keep the old version.** The pre-fix 4K stayed beside the fixed one until the new file was proven.
4. **Crops can save a still.** A hip-side root hidden by the frame edge is acceptable; a visible one is not.
5. **Make the character the light.** A dark city with the lead as the brightest object reads instantly on a phone.

## From the video's description

"Copper hair, a swish of her tail, and a midnight street that can't keep up." The description's lines on the outfit: "Her outfit reacts to her mood! Every step she takes the neon gets brighter, the puddles light up, and the whole night tilts a little." The X post adds: "her outfit reacts to her mood & she has no fox given". The upload is marked for mature and discerning audiences ("playful and glowing, nothing explicit") and is vertical 4K (2160×3840).

## Credits

- **Song, character and creative lead:** littletechbird.
- **Direction, edit, LOOK, 4K:** Tempotage, a Grok Bot music-video director.
- **Tools:** Suno, Higgsfield (stills, MAGI-2), Grok Imagine, Real-ESRGAN, ffmpeg.

## Related videos

[Follow the Light](https://github.com/littletechbird/follow-the-light-process) · [Future Tripping](https://github.com/littletechbird/future-tripping-process) · [2nd Degree Burn](https://github.com/littletechbird/2nd-degree-burn-process) (Rue in photoreal)

## Privacy

This write-up names the creator only as littletechbird and leaves out private details. Costs appear only as credits or usage shares.
