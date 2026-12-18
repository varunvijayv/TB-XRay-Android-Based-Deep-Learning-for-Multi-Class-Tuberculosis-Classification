# TB-XRay: Android-Based Deep Learning for Multi-Class Tuberculosis Classification

An Android application that uses a deep learning model to classify chest X-ray images into three categories: **Healthy**, **Sick (Non-TB)**, and **Tuberculosis (TB)**.

The application integrates a ResNet-18 model converted to ONNX format, enabling on-device image classification through ONNX Runtime without requiring a remote inference server.

## Features

- **Three-Class Classification:** Identifies Healthy, Sick (Non-TB), and Tuberculosis cases.
- **On-Device Inference:** Performs predictions locally using ONNX Runtime.
- **Image Selection:** Select chest X-ray images directly from the device gallery.
- **Android Interface:** Built using Kotlin and Jetpack Compose.
- **Offline Prediction:** No internet connection is required for model inference.

## System Architecture

![TB-XRay System Architecture](Documentation/Architecture_Diagram.png)

The application follows a straightforward workflow:

1. The user selects a chest X-ray image.
2. The image is processed for model input.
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
│   ├── An Intelligent Deep Learning Framework for Multi-Class Tuberculosis.pdf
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

The Android application is distributed through GitHub Releases.

**[Download TB-XRay Android Application (APK) - v1.0.0](REPLACE_WITH_YOUR_GITHUB_RELEASE_URL)**

### Installation

1. Download the APK from the Releases section.
2. Open the downloaded APK on your Android device.
3. Allow installation from the relevant source if Android requests permission.
4. Complete the installation and launch TB-XRay.
5. Select a chest X-ray image to obtain the classification result.

## Research Paper

For detailed information about the dataset, preprocessing methodology, model development, experimental evaluation, and results, refer to the research paper:

**An Intelligent Deep Learning Framework for Multi-Class Tuberculosis Classification Using Chest X-ray Images**

[Read the Research Paper](Documentation/An%20Intelligent%20Deep%20Learning%20Framework%20for%20Multi-Class%20Tuberculosis.pdf)

## Disclaimer

TB-XRay is an academic research prototype developed for educational and experimental purposes. It is not a certified medical device and should not be used as a substitute for professional medical diagnosis, clinical evaluation, or advice from qualified healthcare professionals.

## Author

**Varun Vijay V.**

Integrated M.Tech in Software Engineering  
Vellore Institute of Technology (VIT), Vellore

---

*Developed as an academic research project on deep learning-based tuberculosis classification using chest X-ray images.*
