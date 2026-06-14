# Smart Camera - Plant Classification

A full-screen, Android-style camera app that performs real-time image classification using TensorFlow.js and the MobileNet pre-trained model, optimized to recognize 1,000 different categories including various plants and flowers.

## What it does

- Captures a live webcam stream in the browser
- Classifies objects (such as plants, pets, etc.) in real time
- Displays the top predicted class and confidence score cleanly on the screen
- **Classification-Only Export** - Instead of recording empty video, the app captures frames only when a classification meets the confidence threshold and compiles them into a condensed MP4/WebM video
- **Intelligent Frame Capture** - Efficiently stores classification events as ImageBitmaps to preserve memory during capture
- **In-Browser Rendering** - Reconstructs the video at a smooth 10 FPS upon stopping the recording
- **WebGPU / WebGL** - GPU-accelerated backends for fast inference without blocking the UI thread
- **MobileNet** - Pre-trained image classification model
- **Gallery & Download** - Recorded clips appear in a sidebar gallery; tap to download the processed file

## How it works

The app initializes the GPU backend and loads the MobileNet model. Once recording is active, the system monitors the video feed but only captures frames when a classification exceeds the user-defined confidence threshold. 

When recording is stopped, the app enters an **Export Phase**: it renders the stored frames sequentially to a hidden canvas, draws the classification label on top, and records the stream using the `MediaRecorder` API. This results in a "highlight reel" video containing only relevant classification events, exported as an MP4 or WebM file.

## Running the app

Simply open `index.html` in a browser. No build step required.

For development with hot reload:

```bash
npm install
npm run dev
```

For the best experience, use a mobile device in portrait mode or your browser's device toolbar.

## What you'll learn

Based on modern web API and TensorFlow.js capabilities, this project demonstrates:

- Loading a pre-trained TensorFlow.js model (MobileNet)
- Initializing WebGPU/WebGL backends for GPU acceleration
- Accessing the webcam stream via the MediaDevices API
- Running real-time inference on video frames without UI thread blocking
- Drawing rendering results to an off-screen canvas for `MediaRecorder`
- Seamlessly recording and exporting browser-generated videos

## Next steps

- Provide your own custom-trained model (like one from Google Teachable Machine)
- Integrate with a backend for notifications (e.g., via WebSockets)

## License

MIT
