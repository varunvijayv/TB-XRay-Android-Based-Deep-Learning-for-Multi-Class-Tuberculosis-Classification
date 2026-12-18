# TB-XRay: Android-Based Deep Learning for Multi-Class Tuberculosis Classification

An Android application that uses deep learning to classify chest X-ray images into three categories: **Healthy**, **Sick (Non-TB)**, and **Tuberculosis (TB)**.

The application integrates a ResNet-18 model converted to ONNX format, enabling on-device image classification through ONNX Runtime without requiring a remote inference server.

## Features

- **Three-Class Classification:** Classifies chest X-ray images into Healthy, Sick (Non-TB), and Tuberculosis.
- **On-Device Inference:** Performs predictions locally using ONNX Runtime.
- **Image Selection:** Select chest X-ray images from the device gallery.
- **Android Interface:** Developed using Kotlin and Jetpack Compose.
- **Offline Prediction:** No internet connection is required for model inference.

## System Architecture

![TB-XRay System Architecture](Documentation/Architecture_Diagram.png)

The application follows this workflow:

1. The user selects a chest X-ray image.
2. The image is preprocessed for model input.
3. The ResNet-18 model performs inference through ONNX Runtime.
4. The application displays the predicted classification.

## Technology Stack

| Component | Technology |
|---|---|
| Deep Learning | PyTorch |
| Model Architecture | ResNet-18 |
| Model Deployment | ONNX |
| Inference Engine | ONNX Runtime |
| Android Development | Kotlin |
| UI Framework | Jetpack Compose |
| Dataset | TBX11K |

## Repository Structure

```text
TB-XRay/
│
├── Documentation/
│   ├── requirements.txt
│   ├── TB-XRay-Android-Based-Deep-Learning-for-Multi-Class-Tuberculosis-Classification.pdf
│   └── Architecture_Diagram.png
│
├── Notebooks/
│   ├── efficientnetb0_TB.ipynb
│   ├── resnet18_TB.ipynb
│   └── tb_mobilenet_TB.ipynb
│
├── Models/
│   ├── best_EfficientNet_B0_v2.pth
│   ├── best_Mobilenet.pth
│   └── best_resnet18_512_pretrained_diagnostic.pth
│
└── README.md
```

## Download Android Application

The Android application is available through GitHub Releases.

**[Download TB-XRay Android Application (APK) - v1.0.0](https://github.com/varunvijayv/TB-XRay-Android-Based-Deep-Learning-for-Multi-Class-Tuberculosis-Classification/releases/tag/v1.0.0)**

### Installation Instructions

1. Open the GitHub Release link above.
2. Download the APK asset.
3. Open the downloaded APK on your Android device.
4. Allow installation from the relevant source if Android requests permission.
5. Install and launch TB-XRay.
6. Select a chest X-ray image to obtain the classification result.

## Research Paper

For detailed information about the dataset, preprocessing methodology, model development, experimental evaluation, and results, refer to the research paper:

**An Intelligent Deep Learning Framework for Multi-Class Tuberculosis Classification Using Chest X-ray Images**

[Read or View the Research Paper (PDF)](Documentation/TB-XRay-Android-Based-Deep-Learning-for-Multi-Class-Tuberculosis-Classification.pdf)

## Disclaimer

TB-XRay is an academic research prototype developed for educational and experimental purposes. It is not a certified medical device and should not be used as a substitute for professional medical diagnosis, clinical evaluation, or advice from qualified healthcare professionals.

## Author

**Varun Vijay V.**


---
