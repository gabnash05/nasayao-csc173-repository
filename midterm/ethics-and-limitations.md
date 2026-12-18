# Ethics and limitations

The project uses [Quick, Draw!](https://github.com/googlecreativelab/quickdraw-dataset) sketches for the Guesser and the ATYPICT/DrawMon dataset for the Referee. Their attribution and source information appear in the [presentation notes](presentation/README.md). Project data and model processing should follow the source licenses and avoid collecting sensitive or identifying information in drawings or chat.

Sketches and visual conventions vary across people and cultures. A model trained on available categories and examples may perform unevenly on unfamiliar drawing styles. Validation on complete sketches does not establish real-time game performance, and the fixed-stage test does not measure a whole game. Keep views derived from the same original drawing in one data split to limit leakage.

The Referee detects evidence of writing; it cannot determine intent. Text may be an ordinary part of a drawing, so warnings are advisory and players decide whether a clue is unfair. False warnings and missed writing are possible. The historical evaluation uses encoded proxy labels, and the [dataset audit](docs/referee/REPAIR-AUDIT.md) found examples where folder names or encoded anchors did not reliably identify visible content. Further reviewed labels and real-game testing are needed before making claims about warning accuracy.

Source and game images differed in foreground/background polarity. Preprocessing checks addressed polarity and blanks, but did not demonstrate improved trained-model performance. Dataset review was bounded and the audit identifies unresolved production prerequisites.

**AI assistance:** The [presentation notes](presentation/README.md) disclose Codex assistance with research, narration, and the HTML deck. ChatGPT/Codex also helped assemble this coursework documentation from the cited project records.
