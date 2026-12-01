# When it fails

Each entry: what you see in the frames, why it happens, and the wording that fixed it. Change one thing, show the new wording and the price, and wait for a yes.

## The model chose its own side, or went almost to profile

**You see:** the person on the wrong half of the frame, or turned so far that one eye is hidden.

**Why:** the prompt said "to the side" or "45 degrees" and left the rest open.

**Fix, on a still:** say the half of the frame and the direction of the look as they appear on screen, "about 30 degrees", and "three-quarter view", then make another still. That costs far less than a video.

**Fix, on a video:** look at the still first. If the still has the wrong side too, the still is the problem: make a new still and get a yes on it. If the still is right and the video is not, the video did not follow the still. Check the still is listed before the clip and that the line "Use the reference image for the exact camera position…" is there, then offer one more run. This did not happen in testing, so there is no proven wording for it; say that when you offer the retry.

## The video came back as the front shot

**You see:** the same view as the clip, only with different colour.

**Why:** the clip is a strong reference and the model copied its camera too.

**Fix:** the first line must say "not the front view". Keep the line "From the reference video take only…" and the line "Do not copy the reference video's camera position". Check the still is listed before the clip.

## The second clip does not match the first

**You see:** a different camera spot or a different room on the next clip from the same shoot.

**Why:** a new still was made, or the still was left out.

**Fix:** use the same still for every clip from the shoot, with the same video prompt and only the spoken words changed.

## The still has flat or dull colour

**You see:** the still looks as grey as the raw frame.

**Why:** the frame came from ungraded footage and the still followed it. This is not consistent: in testing, one still from flat footage stayed grey and another came back graded.

**Fix:** it is not a failure for an editor who grades everything together. If they want finished colour, give GPT Image a frame from the graded export. Not tested on a still, but it worked in a video prompt: "Normal contrast and warm skin tones, not flat or washed out."

## The still copied closed eyes or an open mouth

**Why:** the frame was taken mid-blink or mid-word.

**Fix:** take the frame at a moment with open eyes and a closed mouth.

## The face in the still is not quite them

**Do not start the video on your own.** Say that the video takes the face from the clip, so the still matters for camera position and room. Offer another still with its price, or the video with its price, and let them choose.
