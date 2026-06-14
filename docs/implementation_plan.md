# Convert to Plant Classification App

This plan describes how to convert the existing object detection application into a plant classification app while preserving the WebGPU backend, UI aesthetics, and recording capabilities.

## User Review Required

> [!IMPORTANT]
> **Model Selection:** Since there is no official, generic "Plant Classification" model built directly into `@tensorflow-models`, I propose using the **MobileNet image classification model** (`@tensorflow-models/mobilenet`). It can recognize 1,000 different categories (including many plants and flowers). 
> *If you have a custom-trained model (e.g., from Teachable Machine or converted from Python), we can load your specific `model.json` instead! Let me know if you prefer to use a custom model.*

> [!WARNING]
> **UI Adaptation:** Object detection (COCO-SSD) provides **bounding boxes**, whereas image classification (MobileNet) provides a **single prediction for the entire image**. I will adapt the UI to display the primary classification label elegantly on the screen (e.g., a centered floating badge) and update the video recording logic to capture the full frame with this label, instead of cropping to a bounding box.

## Proposed Changes

### UI Modifications
- Update page title and labels to reflect "Plant Classification".
- Update the UI overlay logic to display the top classification label (e.g., floating at the bottom or top of the screen) instead of drawing bounding boxes over specific objects.

### Code / Logic
#### [MODIFY] index.html
- **Dependencies:** Replace the `@tensorflow-models/coco-ssd` script with `@tensorflow-models/mobilenet`.
- **Model Loading:** Change `cocoSsd.load()` to `mobilenet.load({version: 2, alpha: 1.0})`.
- **Inference Loop:** Remove the custom `detectFrame` (which was needed for async NMS in COCO-SSD) and replace it with `model.classify(video)`. (MobileNet's internal `.classify()` already uses async reads to avoid blocking the WebGPU UI thread).
- **Thresholding:** Filter the `classify()` results based on the `minScore` slider.
- **Rendering & Recording (`drawAnnotatedFrame`):** Instead of blacking out the frame and copying bounding boxes, draw the full video frame to the off-screen canvas and overlay the classification text.

## Verification Plan

### Automated Tests
- N/A (Browser-based testing).

### Manual Verification
- Verify the WebGPU badge still appears correctly on load.
- Ensure the app classifies objects in view and respects the minimum confidence slider.
- Tap the shutter to start recording and verify the recorded MP4/WebM captures the full frame with the classification label overlay.
- Ensure no UI thread blocking occurs during WebGPU inference.
