# Exam Focus Guard — كاشف التركيز

A browser-only attention monitor for exam sessions. It reads the webcam with **MediaPipe Face Landmarker**, watches head pose and iris position, raises alerts when the person stops looking at the screen, keeps a session log, and exports it as CSV.

Everything runs on the device. No frame is uploaded anywhere, there is no server, no account and no install.

**Live demo:** https://hamouda-10.github.io/exam-focus-guard/

![Screenshot](screenshot-desktop.png)

## What it shows

- Live face box and iris markers drawn over the video
- Faces detected in the frame
- Head yaw (left/right) and pitch (up/down) in degrees, with a centre-zero gauge
- Gaze direction from the iris position inside each eye
- A status line: focused, gaze off screen, head turned away, no face, more than one face
- An alert counter with a risk level bar based on the last 60 seconds
- A session log table, downloadable as CSV (UTF-8 with BOM, so Arabic opens correctly in Excel)

## How it works

1. `getUserMedia` opens the webcam and the stream goes into a `<video>` element.
2. `FaceLandmarker` from `@mediapipe/tasks-vision` runs in `VIDEO` mode over that element, up to 3 faces per frame.
3. **Yaw** comes from the nose tip offset against the face centre, scaled by face width. **Pitch** comes from where the nose sits between the eye line and the chin. **Gaze** is the iris centre relative to each eye's corners.
4. The neutral pose differs per face, so the app calibrates on start (and on demand with the **Calibrate** button): the median of a short burst of readings becomes the zero point.
5. An alert fires only when a condition holds long enough (1–1.5 s) and is then quiet for 5 s, so a blink or a glance does not spam the log.

Thresholds live in one `THRESH` object at the top of the script.

## Files

```
index.html               the whole app (HTML + CSS + JS, no build step)
face_landmarker.task     MediaPipe face landmark model, self-hosted
```

The model is loaded from the repo first and falls back to the Google storage URL, so the page keeps working if it is copied somewhere else.

## Run it locally

The camera needs a secure context, so serve the folder over `http://localhost`:

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

Opening the file directly with `file://` will not get camera access in Chrome.

## Notes and limits

- Readings are estimates, not a substitute for human invigilation.
- Lighting matters: a face in a dark room or half out of frame will be missed.
- Camera permission is required; the page explains what to do when it is denied, missing or busy.
- `?autostart=1` starts the camera without pressing the button (used for automated screenshots).

## Stack

MediaPipe Tasks Vision (Face Landmarker), vanilla JavaScript modules, Canvas 2D, CSS grid. No frameworks, no build, no dependencies beyond the CDN module and the model file.
