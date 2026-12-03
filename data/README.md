# Data

라이선스 문제로 원본 이미지는 저장소에 포함하지 않았습니다. 아래 데이터셋에서 내려받아 폴더 구조에 맞게 넣어 주세요.

| 용도 | 데이터셋 |
|---|---|
| 인물 사진 | [DeepFashion-MultiModal (Kaggle)](https://www.kaggle.com/datasets/silverstone1903/deep-fashion-multimodal) |
| 옷 사진 | [Clothes Dataset (Kaggle)](https://www.kaggle.com/datasets/ryanbadai/clothes-dataset) — 배경을 제거한 투명 PNG로 변환해 사용 |

## 폴더 구조

```
data/
├── person/
│   ├── Woman_whole_body_front.jpg
│   ├── Woman_whole_body_back.jpg
│   ├── Woman_whole_body_left.jpg
│   ├── Woman_whole_body_right.jpg
│   ├── Man_whole_body_front.jpg
│   └── ...
├── clothes/
│   ├── Hoodie/1.png
│   ├── Celena_Panjang/1.png      # 긴 바지
│   ├── Gaun/1.png                # 원피스
│   └── ...                       # Blazer, Jeans, Kaos, Mantel, Rok, Sweter 등
├── clothes_anchors.json          # 02·03 노트북용 앵커 템플릿 (10벌)
└── clothes_size_templates.json   # 03 노트북용 앵커 템플릿 (140벌)
```

## 앵커 JSON 형식

옷 이미지마다 어깨·골반·무릎·발목 같은 기준점의 픽셀 좌표를 적어 둔 파일입니다. 워핑할 때 이 좌표를 사람의 포즈 랜드마크에 맞춥니다. `image_path`는 `data/` 기준 상대 경로입니다.

```json
"hoodie_1": {
  "name": "Hoodie 1",
  "image_path": "clothes/Hoodie/1.png",
  "category": "top",
  "anchors": {
    "left_shoulder": [166, 319],
    "right_shoulder": [541, 332],
    "left_hip": [247, 988],
    "right_hip": [467, 995]
  }
}
```
