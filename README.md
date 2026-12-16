**English** · [简体中文](README.zh-CN.md)

# 2026 in review · Two little web projects I built with Codex

If I had to sum up my first six months with Codex in one gesture, I'd open my hand. As my fingers spread in front of the camera, a tight cluster of stars scatters across the screen.

This year I also asked a much simpler question. What exactly is an API? Looking back at my own projects, I realized I'd already used one.

## Try the projects

Choose **Code → Download ZIP** on GitHub, extract the archive, and open either HTML file in Chrome or Edge. Both demos have Chinese controls. You can try both without a camera.

| Project | Start here | Try next |
| --- | --- | --- |
| [Stardust](stardust.html) | Double-click to scatter the particles. Drag to rotate. | Press 1–7 to switch shapes. Press G to enable gestures, allow camera access, then open and close your hand. |
| [A Pelican's Lakeside Ride](pelican-cycling.html) | Slow the ride down with the slider and watch the feet follow the pedals. | Use the button beside the slider to pause when a pedal reaches the top. Click again to resume. |

Stardust is about 37 MB and bundles Three.js and MediaPipe for offline use. Hand tracking runs locally. If your browser blocks camera access for local files, serve the page over localhost or HTTPS. On a touchscreen, drag with one finger to rotate and pinch to zoom.

## September · Why does a smooth animation feel a step behind?

I started with a simple idea. Could I use one hand to change the size and spread of a particle cloud? Once it worked, I found a quick way to test how it felt. Move left, stop suddenly, then move right. Do the particles wobble when I stop? Can they keep up when I change direction?

Three.js can draw the next frame quickly while the hand tracker is still working through old camera frames. The animation looks smooth, yet the hand it's following has already moved on.

Two changes stood out. The tracking worker handles one frame at a time and picks up the newest one when it's ready. An adaptive filter smooths out jitter when my hand is still and responds faster when I move.

In our [image benchmarks](testing.md), median processing time per frame fell by about 68–74%. Measuring the full delay from a hand movement to a visible response still calls for a live camera test.

## October · Getting a pelican to pedal

My favorite line on this page translates roughly as “No hurry. Just chasing a breeze by the lake.”

Slow the animation down and watch one knee. The pedal travels in a circle, the foot has to stay on it, and the knee has to bend to make that possible. The code uses the crank angle to calculate the pedal position and then moves the leg to match. Suddenly I had a very concrete use for trigonometry.

## November · Questions I came back to

I rewrote these notes from my learning conversations.

**What is an API?** In Stardust, the page asks the browser for video through `getUserMedia`. If the user grants permission and a camera is available, the browser returns a media stream. The tracker can then process the frames. If permission is denied, the mouse still works. Now I have three questions to ask about any interface. What do I send? What comes back? What happens if it fails?

**Where does Git fit into publishing on GitHub?** Git records changes on my computer. GitHub lets me share that history. Next time I adjust gesture sensitivity, I want to keep each change alongside results from the same set of tests so I can remember why I kept a particular version.

## What I'd like to try next

I'll repeat the same movements in daylight and at night, opening and closing my hand, stopping abruptly and reversing direction. I'll track processing time, frame rate and how often tracking drops out. Then I'll hand the demo to someone who hasn't read the instructions and see how long it takes them to scatter their first cloud of stars.
