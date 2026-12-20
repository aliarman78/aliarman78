![Ali Arman](./banner.png)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ali%20Arman-0A66C2?style=flat-square)](https://www.linkedin.com/in/aliarman78/)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0009--2672--5484-507D16?style=flat-square)](https://orcid.org/0009-0009-2672-5484)
[![Academic CV](https://img.shields.io/badge/Academic_CV-PDF-142D44?style=flat-square)](https://github.com/aliarman78/aliarman78/blob/main/Ali_Arman_Academic_CV.pdf)

I'm **Ali Arman**, a master's student in Transportation Engineering at **Chang'an University** in Xi'an, China. I hold a bachelor's degree in **Computer Science and Technology** from Weifang University of Science and Technology.

I study **computer vision and machine learning**. My research asks how models can stay accurate when images are blurred, data comes from a new source, or inference time is limited. I plan to pursue a **PhD in Computer Science** focused on robust and efficient machine learning.

## [Real-time traffic sign detection](https://github.com/aliarman78/real-time-traffic-sign-detection)

For my master's thesis, I compared **11 detector configurations** on TT100K. Increasing image resolution helped YOLOv8s detect signs in clear images, but it also made the detector more sensitive to motion blur. I tested whether adding blur during training could recover that performance.

| Research question | What I found |
| --- | --- |
| How much did resolution matter? | Increasing the input size from 640 to 1024 pixels raised clean-image mAP@0.5 from **0.834 to 0.928**. |
| Did blur augmentation help? | With 15 pixels of synthetic horizontal motion blur, mAP@0.5 rose from **0.530 to 0.839** after blur augmentation. On clean images, the score changed from 0.928 to 0.930. |
| How fast was inference? | With TensorRT INT8 on an NVIDIA Tesla T4 at batch size 1, the detector reached **84.1 FPS** at **0.922 mAP@0.5**. |

The resolution and blur comparisons above use seed 0. I trained the baseline and final configurations with **three random seeds** each. Across those runs, mean small-sign mAP@0.5 increased from **0.715 to 0.844**. I also used paired bootstrap confidence intervals to compare results and evaluated the detectors on CCTSDB 2021 under real weather conditions.

[Experimental results](https://github.com/aliarman78/real-time-traffic-sign-detection/tree/main/results) · [Colab notebook guide](https://github.com/aliarman78/real-time-traffic-sign-detection/blob/main/NOTEBOOKS.md) · [Inference requirements](https://github.com/aliarman78/real-time-traffic-sign-detection/blob/main/MODEL.md)

## Other research

- **WaveLite-DG** · I designed a lightweight polyp segmentation network using a MobileNetV3 encoder and wavelet modules. With 7.68 million parameters, it achieved a mean macro Dice score of **0.830** on unseen datasets across three seeds. *First-author manuscript under internal review.*
- **[Transformer model editing](https://github.com/TauhidSakib/COAR-Q1)** · My collaborators and I evaluated 1,224 DistilBERT components. We found that how we selected components to edit had a greater effect on editing quality than the choice of attribution estimator. *Co-first author · Under review at Knowledge-Based Systems.*
- **Camera calibration** · I'm writing a survey of deep learning methods for calibrating vehicle and roadside cameras. *In preparation.*

## Tools and methods

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![ONNX](https://img.shields.io/badge/ONNX-343A40?style=flat-square&logo=onnx&logoColor=white)
![TensorRT](https://img.shields.io/badge/TensorRT-507D16?style=flat-square&logo=nvidia&logoColor=white)
![Git](https://img.shields.io/badge/Git-AB3924?style=flat-square&logo=git&logoColor=white)

- **Training** · Ultralytics YOLO, RT-DETR, timm, Albumentations, Hugging Face
- **Deployment** · CUDA, ONNX Runtime, TensorRT FP16 and INT8
- **Evaluation** · Controlled ablations, multi-seed experiments, cross-dataset testing and statistical equivalence tests

## Academic background

- **M.Eng. in Transportation Engineering**, Chang'an University · Expected July 2027 · Full Chinese Government Scholarship (CSC)
- **B.Eng. in Computer Science and Technology**, Weifang University of Science and Technology · 2024 · [Undergraduate thesis on critical path analysis](https://github.com/aliarman78/time-series-critical-path-analysis)
- **Provincial Second Prize**, Shaanxi Challenge Cup · 2025 · Member of an eight-person autonomous vehicle testing team
- **Teaching assistant** in Python, AI and transportation engineering at Chang'an University
- **Peer reviewer** for *Information Sciences* (Elsevier)
