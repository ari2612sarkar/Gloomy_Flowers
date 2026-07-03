# Gloomy_Flowers

Single-file interactive computer-vision artwork built with plain HTML, Canvas 2D, and MediaPipe Tasks Vision.

## How it works

The app runs entirely in the browser. When the user taps **Allow camera & begin**, it:

1. Requests a webcam stream with `getUserMedia()`.
2. Loads the MediaPipe vision bundle from the CDN.
3. Creates two real-time detectors: a hand landmarker and a face detector.
4. Renders the mirrored camera feed to a full-screen canvas and composites the flower scene on top.

The frame loop is driven by `requestAnimationFrame()`. Each new camera frame is passed through the detectors, and the resulting landmarks are mapped into screen-space coordinates using the current canvas/video scale ratio.

### Gesture mapping

- Left hand openness controls the bloom state of the vase and crown petals.
- Left thumb/index pinch distance controls stem growth and is retained when the hand leaves the frame.
- Right hand openness raises the global glow multiplier for the whole scene.
- Face detection anchors the flower crown near the hairline using eye landmarks when available, with the face box as a fallback.

### Rendering model

- The background is drawn first from the mirrored camera frame.
- A dark radial wash is layered over the feed to keep the scene readable.
- The flower vase, crown, petals, stems, buds, sparks, and fallers are then drawn with additive blending.
- All bloom transitions are eased over time so the animation stays stable between detector updates.

## Run locally

Open `index.html` in a browser, or serve the folder with any static server.

## Deploy to Vercel

### Option 1: GitHub import

1. Push this repo to GitHub.
2. Open Vercel and create a new project from the repository.
3. Set the framework preset to `Other`.
4. Leave build command empty.
5. Leave output directory empty.
6. Deploy.

### Option 2: Vercel CLI

From this folder, run:

```bash
cmd /c npx.cmd vercel@latest deploy --prod --yes
```

On Windows PowerShell, the `npx` shim can be blocked by execution policy, so using `cmd /c` is the most reliable approach.

## Notes

- The app has no build step and no client-side framework runtime.
- `vercel.json` is only used for static hosting behavior.
- Camera access requires `https://` or `http://localhost`.
