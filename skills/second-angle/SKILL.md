---
name: second-angle
description: Use when someone has a talking-head clip filmed with one fixed camera and wants a second camera angle of the same moment, such as a side angle, a B-cam, a cutaway or "another angle", made with AI in Higgsfield (GPT Image and MAGI-2), or when they type /second-angle. Needs the Higgsfield connector.
---

# Second angle

## Overview

One camera on set, a second angle made afterwards.

**Core principle: find the angle on a cheap still, then pay for video once.** A still costs about a seventh of one video try. The video then copies the still's camera position and takes the person, the gestures and the voice from the clip.

Three moves: one frame of the clip, a GPT Image still of the new angle, then MAGI-2 with the still and the clip.

## First: is Higgsfield connected?

Look for the Higgsfield connector's tools (`generate_image`, `generate_video`, `estimate_image_cost`, `estimate_video_cost`, `media_upload`). If they are not there, say this and stop. Ask nothing else.

> Higgsfield isn't connected to this Claude. Add the Higgsfield connector in Claude's settings under Connectors, sign in, open a new chat and run /second-angle again.

## Two rules

**1. One yes per generation.** Before every still, every video and every retry, show the exact prompt and the price the connector quotes, then wait for a yes. A yes covers that one generation and nothing after it. Never state a price from memory.

**2. Never say the lips or the voice match.** You cannot hear. Say so and hand that check to the person.

| Thought | What to do |
| --- | --- |
| "The still looks right to me, on to the video" | Show the still. The person decides the angle, and their yes is what the video waits for. |
| "They said left, that is clear" | It is not. Restate it as it will look on screen and get a yes. |
| "They already said yes to the still" | That yes was for the still. The video has its own prompt, price and yes. |
| "I'll mention how I read it at the end" | By then the credits are spent. Ask first. |
| "A second try will fix it, run it" | Name what went wrong, show the new wording and the price, wait. |

## Steps

### 1. Check the clip first

If there is no clip yet, ask for it (a file path or an attachment) and wait. Checking is free, so do it before any other question:

- **Length:** 4 to 30 seconds. Outside that, say the limit and ask for a trimmed file, or, with ffmpeg, for a start and end time so you can cut it. Stop there: upload nothing and ask nothing else until a clip fits.
- **Shape and content:** tested on 16:9, one person, a camera that does not move. Anything else (vertical, two people, a moving camera): say it was not tested and go on only on a yes.
- **Sound:** the video takes the voice from the clip. If the clip has no sound, say so and ask for the version with sound.
- **Flat colour:** if the frame is grey, ungraded footage, say the still may come back grey too or may come back graded; it did both in testing. A frame from the graded export avoids the guess.

Questions that come out of this check can go in the same message as the step 2 questions.
- **With ffmpeg:** read the length and shape, and pull one frame, 1920 wide, at a moment with open eyes and a closed mouth.
- **Without ffmpeg:** offer once to install it. On a no, ask for a screenshot of the clip (eyes open) and its length in seconds. Everything below works from screenshots.

### 2. Collect the rest

Ask, in one message, only for what you were not given:

- which way the person should look in the new shot
- the exact words they say in the clip
- a still of the angle from an earlier run, if they have one (then skip step 4)

**Sides.** "Camera on the left" means different things to different people. Always restate it as it looks on screen and wait for a yes, even when they named a half or a direction themselves:

> So in the new shot they sit in the left half of the frame and look toward the right of the screen. Yes?

Left half of the frame goes with looking screen-right. Right half goes with looking screen-left. If they only said "camera on the left", offer that reading (left half, looking right) and confirm it.

### 3. Fill the prompts

Look at the frame. Fill both prompts in `references/prompts.md` from what you see.

### 4. Make the still

Upload the frame. Quote. Show the still prompt and the price. Wait. Generate. Show the still and ask one thing: **is this the angle?**

Say that the still is judged for camera position and room, because the video takes the face from the clip. Then go by their answer:

- **Yes:** go to step 5.
- **No, wrong angle:** ask what to change, change only the sentence that covers it, and go round again with a new quote.
- **Right angle, but the face is not them:** say the video takes the face from the clip and that you cannot promise the result. Then offer both and let them choose: another still, with its price, or the video, with its price.

### 5. Make the video

Upload the clip. Quote with the settings in `references/models.md`: the still first, then the clip. Show the video prompt and the price. Wait. Generate. A 6-second clip takes about seven minutes.

### 6. Check the result

Compare frames from the start, middle and end with the real clip (ffmpeg), or ask for three screenshots of the result: near the start, the middle and the end. Say what you could not check from what you were given. Report plainly:

- Did the camera move off the front view, to the still's spot?
- Does the person look the way that was asked, with both eyes visible?
- Same person, same clothes?
- Do the gestures land at the same moments?

Then say you cannot judge the lips or the voice.

### 7. If the angle is wrong

Read `references/when-it-fails.md`. Name what went wrong, show the changed wording and the new price, and wait for a yes.

### 8. Hand over

- The video file and what was spent.
- The still. **Reuse it for every other clip from the same shoot:** the same still, the new clip, and the same video prompt with the new words give a matching camera.
- Three checks that are theirs: the face at full size; the lips, with the AI clip muted and the real sound under it; the room, which is invented and holds up for a few seconds.
- The result is 1080p at 25 frames a second, whatever the source was, and can run a few frames longer than the clip. Tell them to conform it in their editor.
- Colour: if the result is graded and their clip is flat, or the other way round, say the two will not cut together until both are graded the same.

## Reference files

- `references/prompts.md`: both prompts and how to fill each bracket. Read at step 3.
- `references/models.md`: model limits, settings and the order of references. Read at steps 4 and 5.
- `references/when-it-fails.md`: the known failures and the wording that fixed them. Read at step 7.
