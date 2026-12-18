# Midterm project results

These results describe the runs presented in [More Than Meets the AI](presentation/More-Than-Meets-the-AI.html). They are not measurements of overall game performance.

## Guesser

Both approaches fine-tuned a pretrained ViT-Tiny with a 345-class head. Model A trained on complete Quick, Draw! sketches; model B used complete and timed partial views. They shared initial weights and a training budget.

| Model | Accuracy | Loss | Evaluation scope |
| --- | ---: | ---: | --- |
| A: complete views | 78.54% | 0.850 | Complete-drawing validation, selected training checkpoint |
| B: partial and complete views | 74.26% | 1.042 | Complete-drawing validation, selected training checkpoint |

These results do not establish how early either model guesses or its accuracy in live games. The presentation separately shows a held-out test of the first correct prediction across ten fixed drawing stages, covering 172,500 drawings; it is not a gameplay score. The sample profiles described in the Guesser report have conflicting identifiers, so the validation results above are not attributed to a particular profile. See [presentation notes and sources](presentation/README.md).

## Referee

The historical final evaluation used encoded proxy labels and a 0.5 threshold:

| Channel | Precision | Recall | F1 |
| --- | ---: | ---: | ---: |
| Text | 0.78 | 0.70 | 0.74 |
| Number | 0.56 | 0.03 | 0.06 |

The limited number recall indicates many proxy-labeled numbers were missed. These are not independently reviewed ground truth or verified real-game warning accuracy. The relationship between the reported charts and deployed weights is unconfirmed. Input-polarity and blank-canvas repairs were checked as preprocessing, not as evidence of improved accuracy; see the [repair audit](docs/referee/REPAIR-AUDIT.md).

The slides include selected confidence examples. They illustrate individual predictions and do not represent aggregate performance. The underlying charts and reports are linked in the [presentation source trail](presentation/README.md).
