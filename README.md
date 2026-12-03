# virtual-try-on
Image-based virtual clothing try-on with MediaPipe Pose &amp; OpenCV warping

# Image-Based Virtual Clothing Try-On
컴퓨터비전 수업 팀 프로젝트 (4인, 2025-2) · 이화여대

사진 한 장에서 MediaPipe Pose로 관절을 찾고, 옷 이미지를 관절 위치에 맞게
변형·합성하는 가상 피팅 파이프라인

![result](results/final_synthesis_1.png)

## My Role
- 포즈 검출 모듈: 33개 랜드마크 → 피팅용 13개 핵심 좌표 추출 (`01_pose_detection.ipynb`)
- 하의 분할 워핑: 다리별 crop → 3점 아핀 → 가우시안 알파 블렌딩 (`02_warping_pipeline.ipynb`)
- 입력 품질 필터: 핵심 랜드마크 visibility 평균 < 0.90이면 워핑 제외
- 보고서·발표 자료 작성

## Pipeline
1. Pose Detection (MediaPipe Pose, model_complexity=2)
2. Garment Warping: Affine → Homography + RANSAC → Piecewise masking & blending
3. Synthesis

## Results
| 설정 | 정면 visibility | 후면 visibility |
|---|---|---|
| Baseline (complexity 1) | 0.935 | 0.673 |
| Tuned (complexity 2) | 0.971 | 0.817 |

## Data
- 인물: [DeepFashion-MultiModal (Kaggle)](https://www.kaggle.com/datasets/silverstone1903/deep-fashion-multimodal)
- 옷: [Clothes Dataset (Kaggle)](https://www.kaggle.com/datasets/ryanbadai/clothes-dataset)
- 라이선스 문제로 원본 이미지는 포함하지 않았습니다.

## Environment
Python 3, opencv-python 4.12.0.88, mediapipe 0.10.14 (Google Colab)
