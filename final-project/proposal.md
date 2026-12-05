# CSC173 Deep Computer Vision Project Proposal

**Student:** Kim Gabriel Nasayao, [Student ID]  
**Date:** [Submission Date]

## 1. Project Title

**Watt’s the Meter? Reading Electricity Meters from Smartphone Photos**

## 2. Problem Statement

Landlords, homeowners, boarders, and utility workers often have to visit older electricity meters in person, read the display, and write down the value by hand. This is especially difficult when a meter is mounted high, tucked into a narrow space, or positioned where it is hard to get a close, straight-on view. The project will help people record these readings from smartphone photos taken from an accessible position, even when the display appears small, tilted, or affected by glare. The prototype will read LCDs and mechanical rolling counters and show the detected register alongside the proposed reading so the user can check it before recording it.

## 3. Objectives

- Build a reproducible pipeline for preparing labels, fine-tuning a register detector and digit recognizer, and evaluating both models on held-out data.
- Measure the effect of fine-tuning PARSeq-Tiny by comparing its pretrained and fine-tuned checkpoints with the existing PP-OCRv5 Mobile reader on identical labeled crops. Compare RF-DETR Nano and YOLO11n with the same reader on the same full photos.
- Measure exact-match accuracy on held-out electricity photos and report results separately for LCD and mechanical rolling registers. Report character error rate for OCR and mean average precision for register detection. Count missed registers as end-to-end errors.
- Demonstrate photo upload, register localization, and digit recognition in a local prototype that shows the crop for verification.

## 4. Dataset Plan

- **Electricity meters.** Reuse YUVA-EB v1 digit annotations and the existing verified SIPL Electricity Meter v4 rolling-digit transcriptions for recognition. Use register boxes from EMR v3 and SIPL, plus boxes derived from the union of the YUVA-EB digit boxes, for detection. The deadline run uses the local archives and existing labels. [YUVA-EB dataset](https://data.mendeley.com/datasets/fnn44p4mj8/1)
- **Water meters.** Use the cleaned Dryad five- and six-digit crops as additional recognition training data. Convert the register masks to boxes for auxiliary detection training. Sample by source so the larger water dataset does not dominate the electricity training examples. Retain the publisher’s test sets and report water detection and crop recognition separately because the two subsets lack verified photo-to-transcription links. [Dryad dataset](https://datadryad.org/dataset/doi:10.5061/dryad.7d7wm3860)
- **Target labels and splits.** The detector has one class, the reading register. The OCR target is the digit string, including leading zeros. Record archive versions and label conversions, check for duplicates, and keep all known photos of the same physical meter in one split. Use validation for model selection and hold out the test sets for final evaluation.

## 5. Technical Approach

```mermaid
flowchart LR
    A[Phone photo] --> B[RF-DETR Nano locates the register]
    B --> C[Crop from the original photo]
    C --> D[PARSeq-Tiny reads the digits]
    D --> E[Show the crop and reading for verification]
```

Initialize RF-DETR Nano from its COCO-pretrained weights and PARSeq-Tiny from its released scene-text checkpoint. Train the two models separately with short fine-tuning runs selected on validation. Check memory with a small batch on the NVIDIA GeForce GTX 1650 Ti with 4 GiB of VRAM before training. Use the existing YOLO11n detector and PP-OCRv5 Mobile reader as baselines. At inference, map the detector’s box back onto the original photo to preserve digit detail in the crop. [RF-DETR training guide](https://rfdetr.roboflow.com/latest/learn/train/) · [PARSeq fine-tuning guide](https://github.com/baudm/parseq#training)

For the electricity benchmark, evaluate the same recognizer on each full image, its manually annotated crop, and its detector crop. Score exact digit strings first. Evaluate exact numeric kWh readings where the display’s decimal convention is known and the reference reading is verified.

## 6. Expected Challenges & Mitigations

| Challenge | Mitigation |
| --- | --- |
| Few verified mechanical electricity readings | Use the existing SIPL labels and give the test counts beside results. Treat the two verified rolling-electricity test readings as individual cases when discussing transfer. |
| Small, tilted, or reflective registers | Crop from the original resolution, use training augmentation that preserves the transcription, and inspect examples where glare or framing causes errors. Ask for another photo when the display is unreadable. |
| Wheels between digits and inconsistent decimal placement | Preserve the displayed transcription and apply a decimal convention only when it is known for the meter. Flag ambiguous readings for manual confirmation. |
| Duplicate photos and incomplete meter identities | Audit exact and suspected duplicates, group captures by physical meter where identifiable, and document gaps in the split audit. |
| Limited GPU memory | Use lightweight pretrained models, test smaller batches before full training, and train the detector and recognizer separately. |
