# Midterm Project Reflection

**Kim Gabriel A. Nasayao**  
**Project:** More Than Meets the AI

Working on More Than Meets the AI helped me see how a model's evaluation needs to match the situation where it will be used. Our drawing game explores whether a Vision Transformer can recognize sketches as they develop while a separate model flags possible written clues. A finished sketch and an incomplete canvas do not give the model the same information, so accuracy on complete drawings alone cannot tell us how well the Guesser will perform during a game.

One lesson was the importance of preparing data around the question being studied. Quick, Draw! stores timed strokes, which let us reconstruct partial views of a sketch. The slides compare a model trained on complete drawings with one trained using a mixture of complete and partial views. They also show why we split original drawings before generating views: partial images from the same original need to stay in the same partition to avoid data leakage. This made the distinction between training, validation, and held-out testing more concrete to me.

Another challenge was the time needed to acquire and process the full sketch dataset. We used smaller data profiles that retained all 345 categories while reducing the number of examples per category. This helped us iterate sooner and taught me that a manageable development dataset can be useful for checking a pipeline before committing to a larger run. The profiles used different source samples, though, so they were not a controlled test of dataset size.

One mistake that stood out was overlooking the difference between the Referee's training images and the game's canvas. The source drawings were white on black, while players drew black on white. This mismatch showed me why it is important to inspect the actual pixels entering a model and test simple cases, including an empty canvas. The team added preprocessing to normalize the foreground and handle blank canvases before classification. Checks confirmed those preprocessing behaviors, but they did not establish improved model accuracy; corrected production retraining remained pending in the presentation.

The project changed how I think about building an intelligent system: selecting a model is only one part of the work. Data preparation, evaluation design, preprocessing, and communicating limitations all affect whether a result is useful. In future projects, I want to test inputs that resemble actual use earlier, keep evaluation splits clear, and explain what each metric can and cannot support.

**AI-use disclosure:** ChatGPT/Codex helped draft this reflection from the project slides. I am responsible for reviewing it and ensuring that it reflects my own learning.
