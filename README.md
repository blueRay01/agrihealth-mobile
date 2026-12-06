# Agrihealth Mobile

Android app that detects rice leaf diseases from a photo. Classification runs
on-device with a quantized model, so it works without internet.

<p>
  <img src="screenshots/img_1.png" width="240" alt="Splash screen" />
  <img src="screenshots/img_2.png" width="240" alt="Home screen" />
</p>

## Features
- Capture or upload a rice leaf photo
- On-device disease classification (no internet needed)
- History of past predictions

## Tech Stack
- Kotlin, Jetpack Compose
- TensorFlow Lite (quantized model)
- [add: CameraX, Room, etc. if you used them]

## Model Training
Trained in [`model-training/FinalModel1.ipynb`](model-training/FinalModel1.ipynb)
and exported to TensorFlow Lite with dynamic-range quantization for on-device inference.

- **Architecture:** MobileNetV2 (ImageNet pretrained, frozen) + GlobalAveragePooling2D,
  Dense(128, ReLU), Dropout(0.4), Dense(10, softmax)
- **Dataset:** [Philippines Rice Diseases](https://www.kaggle.com/datasets/shrupyag001/philippines-rice-diseases)
  (Kaggle), split 2,744 / 589 / 591 for train / validation / test
- **Classes (10):** bacterial leaf blight, healthy rice plant, narrow brown spot,
  ragged stunt virus, rice blast, rice false smut, sheath blight, sheath rot,
  stem rot, tungro virus
- **Training:** Adam, batch size 32, 25 epochs, input 224×224
- **Test accuracy:** 92.4% (macro F1 0.92)

## Download
Get the APK from the [Releases](../../releases) page and install it on an Android device.

## Build from Source
1. Clone the repo
2. Open in Android Studio (Gradle JDK 17 to 21)
3. Sync and run the `app` configuration