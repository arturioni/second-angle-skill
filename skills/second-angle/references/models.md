# Models and settings

All of this goes through the Higgsfield connector. The tools are named here by their short names; your connector may show them with a prefix.

## The still: GPT Image

| Setting | Value |
| --- | --- |
| model | `gpt_image_2_6` |
| aspect_ratio | the clip's shape (`16:9` tested) |
| resolution | `2k` |
| quality | `high` |
| medias | the frame, role `image_references` |

Flow: `media_upload` (then PUT the bytes to the URL it returns, then `media_confirm`), `estimate_image_cost`, show the price, wait for a yes, `generate_image` reusing the quote.

## The video: MAGI-2

| Setting | Value |
| --- | --- |
| model | `magi_2` |
| duration | the clip's length, rounded to a whole second |
| aspect_ratio | the clip's shape (`16:9` tested) |
| resolution | `1080p` (the only one) |
| generate_audio | `true` |
| enhance_prompt | `false` (the prompt is already exact) |
| medias | first the still, role `image_references`; then the clip, role `video_references` |

Flow: upload the clip, `estimate_video_cost`, show the price, wait for a yes, `generate_video` reusing the quote. A still made in this chat can be passed by its job id; no upload needed.

If the clip is refused for its size, make a 1080p copy with ffmpeg, or ask the person for a 1080p export.

## What MAGI-2 accepts

- 4 to 30 seconds, whole seconds. 1080p only.
- Shapes: 21:9, 16:9, 4:3, 1:1, 3:4, 9:16.
- It makes its own sound, voice included.
- Inputs: words alone, a first frame, a first and last frame, or references: up to 10 images, up to 5 videos (2 to 30 seconds each, 30 in total), up to 5 audio clips.
- A first frame cannot be mixed with references. This skill uses references.
- Output came back at 25 frames a second in every test, whatever the source.

## What was tested

One reference video with one reference image, 6-second clips, 16:9, one person, a locked camera. Anything else works on paper and was not tested: say so before spending.

## Prices

Always from `estimate_image_cost` and `estimate_video_cost`, never from this file. For a sense of scale only: on 1 December 2026 a still was quoted at 2 credits and a 6-second video at 15.
