# CSC173 Deep Computer Vision Project Progress Report

**Project:** Watt’s the Meter?\
**Student:** Kim Gabriel Nasayao, 2023-0002\
**Date:** December 13, 2026\
**Repository:** [Watt’s the Meter?](https://github.com/gabnash05/watts-the-meter)

Watt’s the Meter? is a local web app for reading electricity and water meters. A detector finds the display in a phone photo, and a digit reader transcribes the original-resolution crop. The user checks the crop, corrects the reading if needed, and saves the verified value for usage tracking and bill estimates. [App and run instructions](https://github.com/gabnash05/watts-the-meter/tree/main/showcase)

## Current Status

| Milestone | Status | Notes |
| --- | --- | --- |
| Dataset Preparation | Completed | Built and audited separate inventories for register detection and digit reading. |
| Initial Training | Completed | Trained electricity and Dryad baselines before developing mixed-utility models. |
| Baseline Evaluation | Completed | Compared stock and fine-tuned OCR on labeled crops, then evaluated 25 detector–reader pairings on a common full-photo validation set. |
| Model Fine-tuning | Completed for current runs | Trained a shared v4 YOLO11n detector and fine-tuned PARSeq-Tiny on tight and wider register crops. |
| Web App | Working local prototype | Supports photo capture and upload, live scanning, reading review and correction, saved readings, and bill forecasts. |

The Scan screen takes a photo or opens an existing one. On localhost or trusted HTTPS, Live scan shows a register box and marks the reading stable after two consecutive matching predictions. The Review screen lets the user adjust the crop and rerun the reader, correct individual digits, move the decimal point, or type the reading. Dev mode exposes model selection, test photos, confidence scores, and detector and reader heatmaps.

The Bill forecast screen tracks dated readings by house and utility in the current browser. With readings on at least two different dates, it can estimate billing-cycle usage and calculate an estimated charge when the user supplies a unit rate.

## 1. Dataset Progress

The consolidated v4 detector inventory contains 30,917 training photos, 3,568 validation photos, and 13,632 test photos. It uses one register class. The reader inventory contains 7,275 training readings, 887 validation readings, and 2,427 test readings. Verified matches between photos and transcribed crops supplied wider views for part of the reader data. [V4 data and training workflow](https://github.com/gabnash05/watts-the-meter/tree/main/src-v4)

The earlier Dryad-only workflow used the following splits.

| Cleaned Dryad split | Training | Validation | Test |
| --- | ---: | ---: | ---: |
| Register detection, full photos | 29,435 | 3,270 | 13,391 |
| Digit recognition, labeled crops | 7,748 | 861 | 2,400 |

The detector has one class, the reading register. Its boxes come from the dataset’s segmentation masks. The recognizer predicts five- or six-digit strings and preserves leading zeros. Validation came from the publisher’s training sets, and the official test splits were kept separate. The audit checked exact pixel duplicates, malformed training transcriptions, and conflicting boxes.

![Dryad training examples showing a full photo with a labeled register and an independent labeled OCR crop](images/dataset_sample.png)

The detection and OCR images are separate training examples from Zhao et al.’s word-wheel water-meter dataset. [Dryad dataset](https://doi.org/10.5061/dryad.7d7wm3860)

## 2. Training Progress

The earlier Dryad detector used 512-pixel inputs and batches of four on a GTX 1650 Ti with 4 GiB of VRAM. Its training log records 49 epochs from a run configured for 50. The OCR run saved a checkpoint at epoch 30. Validation exact match was used to choose the OCR model.

![Training and validation box loss across 49 logged YOLO11n epochs](images/loss_curve.png)

![Validation mAP at IoU 0.50 and across IoU 0.50 to 0.95 over the same run](images/map_curve.png)

### Earlier Dryad register detection

| Metric | Validation (3,270 photos) | Test (13,391 photos) |
| --- | ---: | ---: |
| mAP@0.50 | 99.50% | 99.50% |
| mAP@0.50:0.95 | 86.79% | 84.24% |
| Precision | 99.96% | 99.99% |
| Recall | 99.88% | 99.95% |

### Dryad digit recognition on labeled crops

| Split | Stock exact match | Fine-tuned exact match | Stock character error rate | Fine-tuned character error rate |
| --- | ---: | ---: | ---: | ---: |
| Validation (861 crops) | 29.27% | 94.54% | 39.01% | 1.14% |
| Test (2,400 crops) | 40.71% | 97.17% | 32.20% | 0.64% |

The fine-tuned recognizer matched 2,332 of 2,400 test crops.

### Current mixed-utility models

The shared v4 detector ran for 20 logged epochs and scored 99.49% mAP@0.50 and 78.92% mAP@0.50:0.95 on its 3,568 validation photos.

The common validation comparison scored exact digit strings, including leading zeros, from 46 full photos. A detector miss counted as an incorrect reading. The table shows selected results from the 25 pairings. [Benchmark procedure](https://github.com/gabnash05/watts-the-meter/tree/main/src/validation)

| Detector | Digit reader | Exact full-photo reads |
| --- | --- | ---: |
| Mixed YOLO11n | v4 PARSeq-Tiny, best overall | 36/46 (78.26%) |
| Mixed YOLO11n | v4 PARSeq-Tiny, best on wide crops | 36/46 (78.26%) |
| Mixed YOLO11n | v3 PARSeq-Tiny | 34/46 (73.91%) |
| Shared v4 YOLO11n | v4 PARSeq-Tiny, best overall | 33/46 (71.74%) |
| RF-DETR Nano | v4 PARSeq-Tiny, best overall | 17/46 (36.96%) |

The app starts with the mixed YOLO11n electricity checkpoint and the v4 best-overall PARSeq-Tiny reader when both are available. The 46-photo comparison informs model selection. A separate end-to-end test on unseen physical meters is still pending.

The v4 PARSeq-Tiny run alternated tight and wider views for 1,780 of 7,275 training readings, using one view per reading each epoch. On 47 paired validation readings, the best-overall checkpoint read 40 tight crops and 37 wider crops exactly. The checkpoint selected for wide-crop accuracy read 40 tight crops and 39 wider crops exactly. Both checkpoints used the same mixed-crop training run. Measuring the contribution of the wider views requires a matched tight-only training run.

## 3. Challenges Encountered & Solutions

| Issue | Status | Resolution |
| --- | --- | --- |
| Small registers amid other text | Addressed in the prototype | Detect the reading window first and crop from the original photo. The paired electricity test measures the effect of cropping with the same reader. |
| Incorrect or duplicate labels | Audited | Checked exact pixel duplicates, excluded malformed OCR training transcriptions, and removed two detection training examples with conflicting boxes. |
| Limited rolling-digit electricity evaluation | Open | Added a larger rolling-digit water-meter benchmark. More labeled photos from distinct electricity meters are needed to test transfer. |
| Incomplete photo-to-crop links and meter IDs | Partly addressed | Used verified links for full-photo scoring. Some Dryad crops still lack source photos, and some physical-meter IDs remain unknown. |
| Extra background in detector crops | Evaluated | Added wider views from matched original photos while keeping the same digit labels. Compared tight and wider views of the same validation readings to measure sensitivity to extra background. [Scene text recognition study on crop-boundary variation](https://ojs.aaai.org/index.php/AAAI/article/view/4895) |
| Unclear digits and imprecise crops | Addressed in the app | Show the crop beside the prediction and let users adjust it, reread it, or enter the reading manually. |

## 4. Next Steps (Before Final Submission)

- [ ] Evaluate the final pipeline on held-out electricity and water photos. Keep repeated captures of the same physical meter together where its identity is known and report LCD and rolling-digit results separately.
- [ ] Review six-wheel, partially rotated, and hard-to-read displays and document when to retake the photo or correct the reading.
- [ ] Check the complete workflow on a physical phone over Wi-Fi, including capture, review, saving, and forecasting.
- [ ] Record the five-minute demo and complete the final project README with results and run instructions.
