# Smart Camera - Plant Identification

A full-screen, Android-style camera app that identifies plants in real time using a **custom TensorFlow.js model** you train for your species (via [Google Teachable Machine](https://teachablemachine.withgoogle.com/)).

## What it does

- Captures a live webcam stream in the browser
- Identifies plants using your own trained model (species you define)
- Displays the top predicted label and confidence score on screen
- **Identification-only export** — records frames only when a prediction meets the confidence threshold and compiles them into a condensed MP4/WebM video
- **WebGPU / WebGL** — GPU-accelerated inference without blocking the UI thread
- **Gallery & download** — recorded clips appear in a sidebar gallery; tap to download

## Setup

### 1. Add your plant model

Train a model in [Teachable Machine](https://teachablemachine.withgoogle.com/) (Image Project → Export → Tensorflow.js), then copy the exported files into `models/plant-model/`:

```
models/plant-model/
  model.json
  metadata.json
  weights.bin   (or group1-shard1of1.bin, etc.)
```

See [models/plant-model/README.md](models/plant-model/README.md) for detailed training tips.

### 2. Run the app

```bash
npm install
npm run dev
```

Open the dev server URL in your browser and allow camera access. For the best experience, use a phone in portrait mode or your browser's device toolbar.

You can also open `index.html` directly, but a local server (Vite) is recommended so the model files load correctly.

## How it works

The app initializes the WebGPU or WebGL backend, then loads your Teachable Machine export from `models/plant-model/`. On each video frame it runs `model.predict()` and shows the best match above the confidence threshold.

While recording, frames with a confident identification are stored as `ImageBitmap`s. When you stop, the app renders them to a canvas at 10 FPS and exports an MP4 or WebM via the `MediaRecorder` API.

## What you'll learn

- Training and exporting a custom image classifier with Teachable Machine
- Loading a TensorFlow.js model in the browser
- WebGPU/WebGL backends for GPU acceleration
- Real-time inference on a webcam stream
- Recording and exporting browser-generated video

## License

MIT
