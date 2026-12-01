# second-angle

A Claude skill that makes a second camera angle of a talking-head clip you filmed with one camera.

It finds the angle on a cheap still first (GPT Image), then gives MAGI-2 the still and your clip. Both run in Higgsfield, through its Claude connector. One still works for every clip from the same shoot, so the cuts look like one second camera.

Free, MIT. The full guide with the prompts and what each run cost is at [arturioni.com/second-camera-angle](https://arturioni.com/second-camera-angle).

## What you need

- Claude with the Higgsfield connector connected.
- A Higgsfield account with credits. Both models are inside it.
- A clip of one person talking to a camera that doesn't move, 4 to 30 seconds long, with its sound.

ffmpeg helps and isn't required. Without it the skill asks you for a screenshot of the clip.

## Install

**The easy way.** Open the Claude desktop app, switch to the Code tab, paste this into a new chat and send it:

```text
https://github.com/arturioni/second-angle-skill

Install this skill, then confirm /second-angle works.
```

**With a command**, in Claude Code:

```text
/plugin install second-angle --marketplace arturioni/second-angle-skill
```

Installed this way the skill also answers to its full name, `/second-angle:second-angle`.

## Use it

```text
/second-angle /path/to/clip.mp4
```

It asks for three things, and only the ones you didn't give:

1. The clip.
2. Which way the person should look in the new shot, left or right across the screen.
3. The exact words they say in the clip.

Then it works in this order:

1. Checks the clip (length, shape, sound).
2. Shows you the prompt and the price of a still, and waits for your yes.
3. Shows you the still and asks if that is the angle. Each extra still is quoted before it's made.
4. Shows you the video prompt and its price, and waits for your yes.
5. Checks the result against your clip and tells you what it sees.
6. Hands you the video and the still. Reuse the still for the next clip from the same shoot.

## What it will not do

- **Spend without asking.** Every still and every video has its own price and its own yes.
- **Judge the lips or the voice.** Claude can't hear. Mute the AI clip, lay your real sound under it, and watch the mouth.

## What it was tested on

Two 6-second interview clips, 16:9, one person, a locked camera, on 1 December 2026. Two stills (one for each side) and three videos, each right on the first try. Two clips made from the same still came back from the same camera spot. Vertical clips, two people in frame and a moving camera were not tested; the skill says so before it spends anything on them.

MAGI-2 returned 1080p at 25 frames a second every time, whatever the source was. Conform it in your editor.

## Files

```
skills/second-angle/SKILL.md                      the steps and the two rules
skills/second-angle/references/prompts.md         the still prompt and the video prompt
skills/second-angle/references/models.md          model limits and settings
skills/second-angle/references/when-it-fails.md   known failures and the wording that fixed them
```

## Licence

MIT. Made by [Artur Rioni](https://arturioni.com).
