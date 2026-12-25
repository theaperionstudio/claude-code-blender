# Claude Code + Blender: build a 3D scene with Python

These are the files from the APERION video
**Claude Code + Blender: How to Build a 3D Scene With Python**.

Claude Code writes one Python file, runs Blender in the background and
checks its own pictures. You never open the Blender window to build the scene.
No add-on, no connector, no plugin.

## Files

| File | What it is |
|---|---|
| `PROMPT.md` | The prompt file. Three parts: what to build, how to run it, how to check the result. |
| `.claude/settings.json` | Lets Claude Code run Blender, Python and FFmpeg in this folder without asking each time. |

## What you need

- [Blender](https://www.blender.org/download/), which is free
- [Claude Code](https://claude.com/claude-code)
- The `blender` command on your PATH. Test it with `blender --version`.

## Steps

1. Make an empty folder.
2. Copy `PROMPT.md` and the `.claude` folder into it.
3. Open `PROMPT.md` and change part 1 to the scene you want.
4. Open a terminal in that folder and start Claude Code:

       claude

5. Type this line:

       Read PROMPT.md and build it.

6. When it says it is done, open `stills/contact_sheet.png` and look at it yourself.

Then ask for changes one at a time, in plain words. For example:
"Make the lamp turn." or "The island is too dark where the camera faces the sun."

## The one command

Everything rests on this command. Claude Code runs it for you:

    blender --background --factory-startup --python-exit-code 1 --python build.py

- `--background` runs Blender without a window.
- `--factory-startup` ignores your personal Blender settings, so the result is the same on every machine.
- `--python-exit-code 1` reports a Python error as a failed run, so Claude Code notices it.

## About the settings file

Read `.claude/settings.json` before you use it. It allows these commands
without a question each time: `blender`, `python`, `ffmpeg`, `ffprobe`
and a few commands that list files. It also accepts file edits in the folder.
Anything else still asks you first. Remove lines you do not want.

The `model` line names the model used in the video. Change it or delete it
to use your own default.

## What to expect

One run on a Windows laptop with an RTX 4060 (8 GB) and 32 GB of RAM,
with Blender 5.3.1, Claude Code 2.1.354 and Claude Opus 5.6 at medium effort:

- The first version took about 7 minutes of work.
- Three changes took about 1.5 to 4 minutes each.
- The final `build.py` had 982 lines.
- 192 frames at 960x540 rendered in 15 min 56 s.
- 192 frames at 1920x1080 rendered in 51 min 5 s.

Your scene and your times will be different.

## What it does badly

- Waves were surface shading, not moving geometry.
- The light beam glowed but did not light what it passed over.
- It cannot watch the animation play. It measures frames and looks at stills.

## Use

Copy these files, change them and use them for anything you like.
