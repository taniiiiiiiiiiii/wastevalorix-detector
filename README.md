# WasteValorix Detector

Object detection model development for the WasteValorix waste-scanning application.

## Project Goal

Improve waste detection by training a custom object detection model for 10 WasteValorix waste categories using the TACO dataset.

## Waste Classes

1. Plastic bottle
2. Plastic bag & wrapper
3. Plastic container/cup
4. Can (metal)
5. Carton/cardboard
6. Paper
7. Glass
8. Styrofoam
9. Cigarette
10. Other litter

---

# Project Progress

## Phase 1: Dataset Preparation

- [x] Selected and prepared the TACO dataset
- [x] Loaded `annotations.json`
- [x] Analysed the original TACO categories
- [x] Created mapping from TACO categories to 10 WasteValorix classes
- [x] Validated the category mapping
- [x] Filtered irrelevant/excluded annotations
- [x] Generated `filtered_annotations.json`
- [x] Generated `class_mapping.csv`
- [x] Created train/validation/test split
- [x] Train: 963 images
- [x] Validation: 207 images
- [x] Test: 207 images
- [x] Generated `split_manifest.json`
- [x] Created `label_map.pbtxt`

### Dataset Statistics

- Original images: 1500
- Images retained: 1377
- Original annotations: 4784
- Relevant annotations retained: 3834
- Target classes: 10

---

## Phase 2: TFRecord Conversion

- [x] Verified image paths
- [x] Converted training dataset to TFRecord
- [x] Converted validation dataset to TFRecord
- [x] Converted test dataset to TFRecord
- [x] Verified TFRecord schema
- [x] Verified image parsing
- [x] Verified bounding box parsing
- [x] Verified class labels

---

## Phase 3: Initial Object Detection Model

- [x] Built custom TensorFlow/Keras object detector
- [x] Used MobileNetV2 with ImageNet pretrained weights
- [x] Input image size: 320 × 320
- [x] Implemented custom YOLO-style grid detection
- [x] Grid size: 20 × 20
- [x] Model output shape: `(20, 20, 15)`
- [x] Implemented target encoding
- [x] Implemented objectness prediction
- [x] Implemented 10-class prediction
- [x] Implemented bounding box prediction
- [x] Implemented augmentation pipeline
- [x] Implemented training pipeline
- [x] Trained initial model
- [x] Evaluated validation and test sets

### Initial Baseline Results

> ⚠️ The initial detector is a baseline and is currently being improved.

- Validation mAP@0.5: `0.0012`
- Test mAP@0.5: `0.0092`

---

## Phase 4: Model Improvement and Debugging

### In Progress

- [ ] Audit invalid bounding boxes
- [ ] Verify target encoding and decoding consistency
- [ ] Debug prediction decoding
- [ ] Audit NMS implementation
- [ ] Audit mAP evaluation
- [ ] Improve objectness/background imbalance handling
- [ ] Improve bounding-box regression
- [ ] Improve augmentation strategy
- [ ] Implement two-stage MobileNetV2 fine-tuning
- [ ] Retrain improved model
- [ ] Evaluate improved validation performance
- [ ] Evaluate improved test performance

---

## Repository Structure

```text
wastevalorix-detector/
│
├── data/
│   └── processed/
│       ├── class_mapping.csv
│       ├── filtered_annotations.json
│       ├── label_map.pbtxt
│       └── split_manifest.json
│
├── models/
│   └── model_config.json
│
├── notebooks/
│   ├── 01_dataset_conversion.ipynb
│   └── 02_train_detector.ipynb
│
├── .gitignore
└── README.md
