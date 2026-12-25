# Build a 3D scene in Blender with Python

## 1. What to build

A lighthouse on a small rocky island at sunset. Calm sea, a low sun,
and the lamp glowing warm. An 8 second camera move around the island
at 24 fps. Original geometry only: no downloaded models or textures.
No text in the picture.

## 2. How to run it

Write everything in one file, build.py. Never open the Blender window.
Run it with exactly this command:

    blender --background --factory-startup --python-exit-code 1 --python build.py

build.py must save lighthouse.blend so I can open it later, and render
stills into a folder named stills. Keep test renders at half size.

## 3. Check your own work

Before you say you are done, render 6 frames spread over the camera move,
put them on one contact sheet, open the sheet and look at it.
List what looks wrong, fix build.py and render again.
When the sheet looks right to you, tell me what you changed
and what you could not fix.
