# RAG Product QA — EX-1280C & DM8SE

This repo contains a Retrieval-Augmented Generation (RAG) QA baseline for two product datasheets:
- ControlSpace EX-1280C
- DesignMax DM8SE

How to run:
1. Open the notebook in `notebook/final_rag_system.ipynb`.
2. Ensure `data/` contains the two product text files and `test_qas.csv`.
3. Run cells in order: preprocessing → embeddings → retrieval → evaluation.

Evaluation:
- `data/test_qas.csv` holds the evaluation questions and gold answers.

Notes:
- Do not commit heavy model weights.
- Set HF or other tokens as environment variables if needed.
