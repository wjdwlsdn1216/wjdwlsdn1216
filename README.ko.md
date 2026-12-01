<div align="center">

[English](https://github.com/wjdwlsdn1216) · **한국어**

# 정진우

**컴퓨터 비전 엔지니어 · 엣지 AI 및 모델 배포**<br>
광주광역시

[포트폴리오](https://jinwoojung.netlify.app/ko/) · [프로젝트 상세](https://jinwoojung.netlify.app/ko/projects) · [이메일](mailto:wjdwlsdn1216@gmail.com)

</div>

엣지 장비에서 실시간으로 동작하는 영상 분석 시스템을 만듭니다. 모델을 학습하고 추론 속도를 최적화하는 일부터 현장 배포까지 맡아 왔습니다. 업데이트 후에도 같은 영상으로 문제를 재현할 수 있도록 데이터와 모델 버전, 설정값을 함께 관리합니다.

## EdgeFarm Count

축사 위에 설치한 카메라 한 대로 지나가는 돼지를 추적해 마릿수를 세고 체중을 추정합니다. 현장에서는 조명이나 카메라 각도가 달라지면 추적이 끊겨 같은 돼지가 두 번 집계되곤 했습니다. 객체 검출·자세 추정·분할 결과를 함께 활용해 추적을 안정화하고, 체중 추정에 필요한 형태 정보를 추출했습니다.

<p align="center">
  <a href="https://www.youtube.com/watch?v=NeIOPk5F-to"><img src="./assets/edgefarm-count.png" width="500" alt="EdgeFarm Count 시연 영상 보기. 축사 상부 카메라 영상에 돼지별 추적 번호와 자세 추정 지점이 표시된 화면"></a>
</p>

| 현장 성과 | 측정 내용 |
| --- | --- |
| 카운팅 정확도 **99.8%** | 현장 운영 조건에서 지나간 개체의 마릿수를 집계한 정확도 |
| 체중 추정 오차 **약 3%** | 2D 카메라 한 대로 돼지 체중을 추정한 오차 |
| 프레임률 **기존의 1.5배** | TensorRT와 INT8 양자화 인지 학습(QAT)을 적용해 정확도를 유지하면서 높인 추론 프레임률 |

[프로젝트 상세](https://jinwoojung.netlify.app/ko/projects) · [시연 영상](https://www.youtube.com/watch?v=NeIOPk5F-to)

## 배포와 운영

- **GPU에서 NPU로 전환.** Jetson과 DeepStream에서 운영하던 서비스를 RK3588·DEEPX M1 기반 장비로 옮겼습니다. GStreamer 큐로 처리 단계를 분리하고 처리 속도에 맞춰 프레임률을 조절해 영상이 밀리는 문제를 줄였습니다. 실시간 카운팅과 추적을 유지하면서 비용과 전력 부담을 낮췄습니다.
- **현장 데이터에서 모델 업데이트까지.** 현장 영상의 자동 수집·라벨링을 재학습과 연결했습니다. 같은 화각의 데이터가 충분히 쌓이면 학습을 시작하고, 학습한 모델을 Google Cloud Storage를 통해 자동 배포하도록 구성했습니다.

**모델·추론** · Python, C++, PyTorch, ONNX, TensorRT, INT8 QAT<br>
**엣지 런타임** · DeepStream, GStreamer, Jetson, RK3588, DEEPX M1<br>
**개발 도구** · Linux, Docker, Bash, Git, VS Code

## 연구 및 수상

- **특허 · 2024년** — [규칙을 기반으로 재난형 가축질병을 예찰하는 장치 및 방법](https://patents.google.com/patent/KR102730691B1/ko). 등록번호 KR102730691B1, 2023년 6월 출원·2024년 11월 등록.
- **논문 · 2023년 12월** — [Identification of Pre-Emptive Biosecurity Zone Areas for Highly Pathogenic Avian Influenza Based on Machine Learning-Driven Risk Analysis](https://www.mdpi.com/2076-2615/13/23/3728), *Animals*.
- **논문 · 2023년 10월** — [영상기반 축산동물 관리를 위한 회전형 동물검출 신경망 연구](https://journal.kics.or.kr/digital-library/56122), 한국통신학회논문지.
- **수상 · 2020년 12월** — 전주정보문화산업진흥원 인공지능을 활용한 비즈니스 창작 해커톤 우수상.
