<div align="center">

**English** · [한국어](https://github.com/wjdwlsdn1216/wjdwlsdn1216/blob/main/README.ko.md)

# Jinwoo Jung

**Computer Vision Engineer · Edge AI & Deployment**<br>
Gwangju, South Korea

[Portfolio](https://jinwoojung.netlify.app/en/) · [Project case studies](https://jinwoojung.netlify.app/en/projects) · [Email](mailto:wjdwlsdn1216@gmail.com)

</div>

I build real-time vision systems that run on edge devices. My work spans model training, inference optimization and field deployment. I track data, model versions and configuration together so I can reproduce a problem on the same footage after an update.

## EdgeFarm Count

An overhead camera tracks pigs as they pass, counts each animal and estimates its weight. Changes in lighting and camera angle could break a track and count the same pig twice. I used detection, pose estimation and segmentation to keep tracks stable and extract the shape features needed for weight estimation.

<p align="center">
  <a href="https://www.youtube.com/watch?v=NeIOPk5F-to"><img src="./assets/edgefarm-count.png" width="500" alt="Watch the EdgeFarm Count demo: an overhead view of pigs with tracking IDs and pose keypoints"></a>
</p>

| Field result | What it measures |
| --- | --- |
| **99.8%** counting accuracy | Counting individual animals under field operating conditions |
| **≈3%** weight estimation error | Estimating pig weight from a single 2D camera |
| **1.5×** the original frame rate | TensorRT inference with INT8 quantization-aware training, while maintaining accuracy |

[Read the case study](https://jinwoojung.netlify.app/en/projects#case-2) · [Watch the demo](https://www.youtube.com/watch?v=NeIOPk5F-to)

## Deployment and operations

- **GPU-to-NPU migration.** I moved a Jetson/DeepStream service to RK3588 and DEEPX M1 hardware. GStreamer queues and adaptive frame rates kept slow stages from building up a backlog, preserving real-time counting and tracking while lowering cost and power requirements. [Migration case study](https://jinwoojung.netlify.app/en/projects#case-1)
- **Field data to model updates.** I connected automatic data collection and labeling to retraining. Once enough samples accumulated for a camera’s field of view, training started and the resulting model was deployed through Google Cloud Storage. [Training and deployment case study](https://jinwoojung.netlify.app/en/projects#case-3)

**Models and inference** · Python, C++, PyTorch, ONNX, TensorRT, INT8 QAT<br>
**Edge runtime** · DeepStream, GStreamer, Jetson, RK3588, DEEPX M1<br>
**Development tools** · Linux, Docker, Bash, Git, VS Code

## Research and recognition

- **Patent · 2024** — [Method and Apparatus for Surveillance of Catastrophic Livestock Disease Based on Rules](https://patents.google.com/patent/KR102730691B1/en). Korean patent KR102730691B1, filed June 2023 and granted November 2024.
- **Paper · December 2023** — [Identification of Pre-Emptive Biosecurity Zone Areas for Highly Pathogenic Avian Influenza Based on Machine Learning-Driven Risk Analysis](https://www.mdpi.com/2076-2615/13/23/3728), *Animals*.
- **Paper · October 2023** — [A Study on Rotated Animal Detection Neural Network for Image-Based Livestock Management](https://engjournal.kics.or.kr/digital-library/56122), *J-KICS*.
- **Award · December 2020** — Excellence Award, AI Business Creation Hackathon, Jeonju IT & Culture Industry Promotion Agency.
