# Image-Based Virtual Clothing Try-On

컴퓨터비전 수업 팀 프로젝트 (4인, 2025.11–2025.12) · 이화여자대학교

사용자 정면 사진 한 장에서 **MediaPipe Pose**로 신체 관절을 찾고, 옷 이미지를 관절 위치에 맞게 **OpenCV 기하 변환**으로 변형·합성하는 가상 피팅 파이프라인입니다.

![final result](results/final_synthesis_1.png)

## My Role (김승원)

| 담당 | 내용 | 노트북 |
|---|---|---|
| 포즈 검출 모듈 | 33개 랜드마크를 검출하고, 의류 피팅에 필요한 13개 핵심 좌표(어깨·골반·무릎·발목 등)만 워핑 모듈로 넘기는 함수 구현 | `01_pose_detection.ipynb` |
| 입력 품질 필터 | 핵심 랜드마크 visibility 평균이 0.90 미만이면 워핑에서 제외 | `02_warping_pipeline.ipynb` |
| 하의 분할 워핑 | 다리별 crop → 골반·발목 기준 3점 아핀 변환 → 가우시안 알파 블렌딩 | `02_warping_pipeline.ipynb` |
| 문서 | 보고서·발표 자료 작성 | `docs/report.pdf` |

## Pipeline

```
입력 사진 ──▶ Pose Detection ──▶ 품질 필터 ──▶ Garment Warping ──▶ 합성 결과
            (MediaPipe Pose)   (visibility)   ├ 상의·원피스: Homography + RANSAC
                                              └ 하의: 다리별 분할 Affine + 알파 블렌딩
```

1. **Pose Detection** – MediaPipe Pose (`model_complexity=2`, `static_image_mode=True`)
2. **Warping** – Affine → Homography + RANSAC → Piecewise masking & blending 순으로 개선
3. **Synthesis** – 가우시안으로 부드럽게 만든 알파 채널로 경계를 자연스럽게 합성

## Results

| 단계 | 결과 |
|---|---|
| Stage 0 · Baseline (변환 없이 덮어쓰기) | ![](results/stage0_baseline.png) |
| Stage 1 · Affine | ![](results/stage1_affine.png) |
| Final · Homography + RANSAC + 분할 합성 | ![](results/final_synthesis_2.png) |

포즈 검출 파라미터 튜닝 결과 (랜드마크 visibility 평균, 인물 사진 기준):

| 설정 | 정면 | 후면 |
|---|---|---|
| Baseline (`model_complexity=1`, `min_detection_confidence=0.3`) | 0.935 | 0.673 |
| Tuned (`model_complexity=2`, `min_detection_confidence=0.7`) | 0.971 | 0.817 |

> visibility는 MediaPipe가 각 랜드마크에 대해 내는 확신도 점수이며, 정답 좌표와 비교한 정확도는 아닙니다.

## Repository Structure

```
virtual-try-on/
├── notebooks/
│   ├── 01_pose_detection.ipynb    # 포즈 검출 모듈 (김승원)
│   ├── 02_warping_pipeline.ipynb  # 품질 필터 + 하의 분할 워핑 (김승원)
│   └── 03_final_demo.ipynb        # 팀 최종 통합본
├── data/                          # 옷 앵커 JSON (이미지는 미포함, data/README.md 참고)
├── results/                       # 단계별 결과 이미지
├── docs/report.pdf                # 최종 보고서 (영문)
└── requirements.txt
```

## How to Run

1. `data/README.md`를 보고 인물·옷 이미지를 `data/person/`, `data/clothes/`에 넣습니다.
2. 패키지를 설치합니다.
   ```bash
   pip install -r requirements.txt
   ```
3. `notebooks/` 폴더에서 노트북을 순서대로 실행합니다. 경로는 각 노트북 맨 위의 `DATA_DIR`만 바꾸면 됩니다 (Colab용 설정도 주석으로 들어 있습니다).

## Limitations & Future Work

- 선형 변환(Affine·Homography) 기반이라 주름, 그림자, 복잡한 몸의 곡선은 표현하지 못합니다.
- 후면·측면 사진은 랜드마크가 가려져 불안정하므로 현재는 정면 사진만 사용합니다.
- 다음 단계로 GMN, Diffusion 기반 VTON 같은 딥러닝 비선형 워핑을 검토할 수 있습니다.

## Environment

Python 3 · opencv-python 4.12.0.88 · mediapipe 0.10.14 · Google Colab

## Team

김승원 · 손현경 · 김서영 · 임가윤
