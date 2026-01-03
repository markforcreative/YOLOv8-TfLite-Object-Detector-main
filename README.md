# YOLOv8 Custom Object Detection for Android

[![Language](https://img.shields.io/badge/Language-English-blue)](#english) [![Language](https://img.shields.io/badge/Language-简体中文-red)](#简体中文)

---

<div id="english"></div>

## 📖 Introduction
This is an Android object detection application powered by **YOLOv8** and **TensorFlow Lite**. 

This project demonstrates the complete pipeline from model training in **PyTorch** to edge deployment on Android devices. The custom model is specifically trained to detect **Nongfu Spring bottles (fs_bottle)** and **Powerbanks**.

> **Note**: This project was developed using **WSL2** (Windows Subsystem for Linux) and accelerated by **NVIDIA RTX 4070**.

## ✨ Key Features
- 🚀 **Real-time Detection**: Efficient on-device inference powered by TFLite.
- 🎯 **Custom Model**: Specialized detection for specific objects (`fs_bottle`, `powerbank`).
- 📱 **Hardware Acceleration**: Full support for GPU and NNAPI delegates for optimal performance.

## 📸 Demo
<div align="center">
  <img src="screenshot.jpg" alt="App Demo" width="300" />
</div>

## 🛠️ Getting Started
1.  Clone this repository.
2.  Open the project in **Android Studio**.
3.  Sync Gradle and run the app on your Android device.
4.  (Optional) You can find the raw `.tflite` model files in the `models/` directory.

## 🔗 Related Projects
- **Model Training Code**: [markforcreative/yolo-custom-detection](https://github.com/markforcreative/yolo-custom-detection)
  *(Contains the PyTorch training scripts and dataset configuration)*

## 🙌 Acknowledgments
This project is built upon the excellent work of the open-source community. Special thanks to:

1.  **YOLOv8-TfLite-Object-Detector** by [Surendramaran](https://github.com/surendramaran/YOLOv8-TfLite-Object-Detector)
    - Provided the core Android TFLite inference framework and YOLO post-processing logic.
    
2.  **Ultralytics YOLOv8** by [Ultralytics](https://github.com/ultralytics/ultralytics)
    - Provided powerful tools for model training and exporting.

---

<div id="简体中文"></div>

## 📖 简介
这是一个基于 Android 的目标检测应用，使用 **YOLOv8** 和 **TensorFlow Lite** 构建。

本项目实现了从 **PyTorch** 模型训练到 **TFLite** 边缘端部署的全流程闭环。目前集成的自定义模型主要用于识别 **农夫山泉瓶身 (fs_bottle)** 和 **充电宝 (powerbank)**。

> **开发环境**：本项目是在 Windows + **WSL2** 环境下开发，并使用 **RTX 4070** 进行模型训练与导出。

## ✨ 核心功能
- 🚀 **实时检测**：基于 TFLite 的高效端侧推理。
- 🎯 **自定义模型**：识别特定物体（农夫山泉瓶身、充电宝）。
- 📱 **硬件加速**：支持 GPU 和 NNAPI 加速，在骁龙系列芯片上表现优异。

## 🔗 关联项目
- **模型训练代码**：[markforcreative/yolo-custom-detection](https://github.com/markforcreative/yolo-custom-detection)
  *(包含本项目的 PyTorch 训练脚本、环境配置及数据集处理逻辑)*

## 🙌 致谢
本项目基于以下优秀的开源项目构建，感谢原作者的贡献：

1.  **YOLOv8-TfLite-Object-Detector** by [Surendramaran](https://github.com/surendramaran/YOLOv8-TfLite-Object-Detector)
    - 提供了核心的 Android TFLite 推理框架和 YOLO 后处理逻辑。
    
2.  **Ultralytics YOLOv8** by [Ultralytics](https://github.com/ultralytics/ultralytics)
    - 提供了强大的模型训练和导出工具。