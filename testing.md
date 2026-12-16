**English** · [简体中文](testing.zh-CN.md) · [Back to the year in review](README.md)

# Stardust · Hand tracking and performance tests

September 12, 2026. The demo runs offline in one HTML file. The camera feed and the user's face stay hidden.

## Design references

- [gesture-particles hand tracker](https://github.com/Wlarskog/gesture-particles/blob/main/src/input/HandTracker.ts) inspired the use of continuous palm position as a control signal. Stardust keeps its seven shapes.
- [One Euro filter](https://gery.casiez.net/1euro/) adapts smoothing to motion speed. This implementation tunes rotation and zoom separately.
- [Google's Hand Landmarker worker](https://github.com/google-ai-edge/mediapipe-samples-web/blob/main/src/workers/hand-landmarker.worker.ts) shows how to process images off the main thread, time inference and release images. Stardust allows one frame in flight.
- [Video frame callbacks](https://developer.mozilla.org/en-US/docs/Web/API/HTMLVideoElement/requestVideoFrameCallback) trigger processing on new frames. A fallback handles hidden video and browsers without callback support.

All measurements below come from local tests. The references informed the design.

## Changes

1. Detect SIMD support and load the accelerated tracker when available. Keep the compatible offline build as a fallback. The previous build used only the slower path.
2. Measure brightness on a small image. Process the original frame in normal light and enhance the full image only when needed.
3. Skip stale frames. Pick the latest camera frame when the worker finishes.
4. Replace the old smoothing method with a One Euro filter and remove the second smoothing pass after inference.
5. Limit motion prediction to 25 ms and cap its range. Reduce or stop prediction on pauses, reversals and stale input.
6. Make Sensitive the default and add Extra Sensitive. Increase the response to rotation, depth changes and small changes in hand openness.

## Same-machine benchmark

Both builds ran on the same computer in the same Chrome environment. The test shifted [Google's pointing_up.jpg and thumb_up.jpg](https://github.com/google-ai-edge/mediapipe/blob/master/mediapipe/tasks/python/test/vision/hand_landmarker_test.py) slightly on a 640 × 480 canvas. A 76% black overlay simulated dim lighting. Each condition used four warm-up frames followed by 24 measured frames. Times are medians inside the worker, including brightness analysis and any enhancement.

| Input | Before | After | Hand detected in each build |
| --- | ---: | ---: | ---: |
| Pointing, normal | 60.7 ms | 15.9 ms | 24/24 |
| Pointing, darkened | 60.7 ms | 19.1 ms | 24/24 |
| Thumbs up, normal | 60.7 ms | 16.0 ms | 24/24 |
| Thumbs up, darkened | 60.7 ms | 19.3 ms | 24/24 |

Median processing time fell by about 68–74%. The pointing detector flagged all 24 pointing frames in each run and never flagged a thumbs-up frame as pointing.

Other checks covered offline startup, hidden video, simulated motion, calibration, mode changes, stops, reversals, tracking loss and recovery, camera release, and desktop and narrow layouts.

The benchmark covers worker processing only. Camera-to-display latency and performance on other devices remain unmeasured. Digitally darkened images cannot reproduce sensor noise, long exposures or motion blur. These tests did not use a live camera under real lighting conditions.

## Controls

Reload the page and press G to enable gestures. Start with the default sensitivity and palm control. Move your palm to rotate, open or close it to spread or gather particles, and point while moving toward or away from the camera to zoom. Choose the highest sensitivity for a larger response. In dim light, keep automatic enhancement enabled and use screen lighting if needed.

The lower Hz / ms readout tracks recognition performance. The top FPS counter measures rendering speed.
