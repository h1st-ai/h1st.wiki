Productive collaboration is a key value proposition of H1st AI, which provide tools for:
  * collaboration between human models (rule-based or fuzzy logic) and machine-learned models
  * collaboration between data scientists in a team, each tackling a subproblem in a decomposed into different graph node

Collaboration tools:
  * Graph decomposition: see [Graph-Explained](../wiki/Human-First-AI-Graph-Explained) and the [H1st Automotive Cybersecurity tutorial, chapter 3](https://h1st.ai/3.%20Using%20H1st.AI%20to%20Encode%20Human%20Insights%20as%20a%20Model%20and%20Harmonize%20Human%20+%20ML%20in%20a%20H1st.Graph.html) for discussion & example of the power of decomposition in action.
  * Ensembling: see https://docs.h1st.ai/api/h1st.core.ensemble.html
  * Schema & Integration Testing: https://docs.h1st.ai/api/h1st.schema.html
  * Model Repository

Model Repository is available out-of-the-box when you subclass from `h1.Model` API e.g. `model.persist()` and `model.load()`. H1st knows how to persist/load Scikit-Learn and Keras models. A simple ML model example with persist/load is available in [examples/HelloWorld/ml_model.py](examples/HelloWorld/ml_model.py).

All you need to do is to set Please set `MODEL_REPO_PATH` in the project's `config.py` or calling `h1.init(MODEL_REPO_PATH="s3://...")`. Model Repository supports local disk or S3 storage.
