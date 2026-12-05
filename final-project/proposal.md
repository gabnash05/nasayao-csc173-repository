# CSC173 Deep Computer Vision Project Proposal

**Student:** Kim Gabriel Nasayao, [Student ID]  
**Date:** [Submission Date]

## 1. Project Title

**Watt’s the Meter? Reading Utility Meters from Smartphone Photos**

## 2. Problem Statement

Landlords, homeowners, boarders, and utility workers often read electricity and water meters by hand. That can be awkward when a meter is mounted high or tucked into a narrow space. Watt’s the Meter? will let users upload a smartphone photo taken from a spot they can reach. The prototype will find the reading window on an LCD or a mechanical rolling counter and show a close-up beside the suggested reading so the user can check it.

## 3. Objectives

- Train a model to find the reading window in a photo of a utility meter.
- Fine-tune a digit reader for LCDs and mechanical rolling counters.
- Check how often the prototype gets every digit right on images held out from training.
- Demonstrate a local upload page that shows the reading window and lets users confirm or correct the suggested digits.

## 4. Dataset Plan

- **Electricity meters.** YUVA-EB provides photos with labeled LCD digits. The project will use EMR and SIPL photos with annotated reading windows to train the detector, and SIPL rolling-counter crops with verified readings to train the digit reader. [YUVA-EB dataset](https://data.mendeley.com/datasets/fnn44p4mj8/1)
- **Water meters.** The Dryad word-wheel dataset provides photos with the reading area marked and separate close-ups with five- and six-digit readings. The marked areas will supply boxes for the detector, and the close-ups will train the digit reader. [Dryad dataset](https://datadryad.org/dataset/doi:10.5061/dryad.7d7wm3860)
- **Data preparation.** Remove duplicates, keep leading zeros in the labels, and set aside images for testing. When photos can be traced to the same meter, keep them together in one split.

## 5. Technical Approach

```mermaid
flowchart LR
    A[Phone photo] --> B[RF-DETR Nano locates the register]
    B --> C[Crop from the original photo]
    C --> D[PARSeq-Tiny reads the digits]
    D --> E[Show the crop and reading for verification]
```

The project will fine-tune two pretrained models. RF-DETR Nano will locate the reading window, and PARSeq-Tiny will read the digits from a crop of the original photo. The prototype will display the crop alongside the suggested digits so the user can correct mistakes before saving a reading.

Testing will check whether the prototype finds the right window and reads every digit correctly. For water-meter images that only have a box or a labeled close-up, each model will be checked on the labels available for that stage.

## 6. Expected Challenges & Mitigations

| Challenge | Mitigation |
| --- | --- |
| Small, tilted, or reflective displays | Crop from the original photo to preserve detail. Let the user try another photo when the digits are hard to see. |
| Wheels caught between digits | Show the close-up so the user can confirm or correct the reading. |
| Limited laptop GPU memory | Train the two lightweight models separately with small batches. |
