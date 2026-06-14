# Plant identification model

This app loads a **custom TensorFlow.js image model** trained for your plants. The easiest way to create one is [Google Teachable Machine](https://teachablemachine.withgoogle.com/).

## Train your model

1. Open [Teachable Machine](https://teachablemachine.withgoogle.com/) and choose **Image Project**.
2. Create one class per plant you want to identify (e.g. `Monstera`, `Snake plant`, `Pothos`).
3. Add 50–200 photos per class:
   - Different angles, lighting, and distances
   - Leaves, flowers, or whole plant — stay consistent with how you'll use the camera
4. Click **Train model**, then **Export model**.
5. Choose **Tensorflow.js** → **Download my model**.

## Install the model

Unzip the download and copy **all** exported files into this folder:

```
models/plant-model/
  model.json
  metadata.json
  weights.bin          (name may vary, e.g. group1-shard1of1.bin)
```

The app expects `model.json` and `metadata.json` at the paths above. Weight shards must sit beside `model.json` (Teachable Machine does this by default).

## Run the app

```bash
npm install
npm run dev
```

Open the URL shown in the terminal, allow camera access, and point the camera at a plant from your training set.

## Tips for better accuracy

- Add an **"Not a plant"** or **"Unknown"** class with photos of backgrounds, hands, and non-plant objects to reduce false positives.
- Retrain when you add new species — export again and replace the files in this folder.
- Use the confidence slider in the app if labels flicker between similar classes.

## Using a non–Teachable Machine TF.js model

If you have another TensorFlow.js image classifier, you can still use it if you provide:

- `model.json` (+ weight files) loadable via `tf.loadLayersModel`
- `metadata.json` with Teachable Machine–compatible fields:

```json
{
  "labels": ["Species A", "Species B"],
  "imageSize": 224
}
```

For advanced setups, you may replace `tmImage.load()` in `index.html` with manual `tf.loadLayersModel()` and preprocessing.
