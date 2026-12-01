# The two prompts

Both were tested on 1 December 2026 on two 6-second interview clips. One still was enough, and both videos came back right on the first try.

Lead-room rule, used in both: **left half of the frame goes with looking screen-right; right half goes with looking screen-left.**

## Still prompt (GPT Image, with one frame of the clip as the reference image)

```text
The same person, in the same clothes, in the same room as the reference photo, seen from a second camera.
The new camera is about 30 degrees round to the side of the original one, at eye level, a medium close-up. The person sits in the [left / right] half of the frame, chest up, in three-quarter view, and looks toward the [right / left] side of the screen, not into this lens.
Keep their face, hair, clothes ([what they wear, and the mic if you can see one]) and hands exactly as in the reference photo.
Behind them: [what this side of the room would show, in a few plain words], softly out of focus.
Bright, natural, finished colour. A photorealistic frame from documentary interview footage, no text, no logos.
```

## Video prompt (MAGI-2, with the still and the clip)

```text
A new side camera angle of the exact same moment as the reference video, not the front view.
Use the reference image for the exact camera position, framing, background and colour.
In the new shot the person sits in the [left / right] half of the frame, chest up, in three-quarter view, and looks toward the [right / left] side of the screen, at the original front camera, which is out of frame. They never look into this lens.
From the reference video take only the person's identity, their clothes ([what they wear, and the mic if you can see one]), their hand gestures and the timing of them, and their voice. Do not copy the reference video's camera position.
They say, in their own natural voice, at the same pace: "[the exact words they say in the clip]".
Accurate lip sync, natural blinks. Photorealistic documentary interview footage, no text, no cuts, no camera movement.
```

## Filling the brackets

| Bracket | How to fill it |
| --- | --- |
| half of the frame, side of the screen | From the yes you got in step 1. Use the same pair in both prompts. |
| what they wear | What the clip shows, in plain words: colour, garment, mic, watch. Look through the whole clip, since a watch or a ring may be out of the one frame. Example: `a dark navy polo shirt with a small lavalier microphone clipped at the collar, a black watch`. |
| what this side of the room would show | Three or four things you can see in the frame, described as being on that side. Example: `a metal shelf with colourful books and a gold-framed mirror on a white wall`. The model has never seen that side of the room, so it builds one from these words. |
| the exact words | Word for word from the person. Do not tidy them. If the clip starts or ends mid-sentence, keep it mid-sentence. |

## What each line of the video prompt is for

- **"not the front view"**, first line: without it a clip can come back as the same front shot with new colours.
- **"Use the reference image for the exact camera position…"**: this is what puts the camera where the still has it.
- **Where they sit and look**: said again in words, as it looks on screen. Never "to the left of the person"; that reads two ways.
- **"take only…" and "Do not copy the reference video's camera position"**: tells the model what the clip is for.
- **The spoken line**: the model makes its own sound and needs the words for the mouth.
- **"no text, no cuts, no camera movement"**: keeps it one locked shot.
