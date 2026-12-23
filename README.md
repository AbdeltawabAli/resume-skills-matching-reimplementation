# Resume Skills Matching

Compares fictional skill summaries to a sample role brief, with a separate toy category example.

## How it works

1. Normalize a short list of aliases and use token matching to find named skills.
2. Report weighted matches and missing required skills without hiding how the ranking was computed.
3. Fit a separate TF-IDF logistic regression on fictional snippets to suggest example categories.

## Run locally

**Stack:** Python, Jupyter Notebook, pandas, scikit-learn.

1. Download or clone this repository and open its folder in a terminal.
2. Install dependencies, then open the notebook:

   ```bash
   python -m pip install notebook pandas scikit-learn
   jupyter notebook resume-skills-matching-reimplementation.ipynb
   ```

3. Run the cells from top to bottom. No separate dataset is required.

## Repository layout

- [`resume-skills-matching-reimplementation.ipynb`](resume-skills-matching-reimplementation.ipynb): Project notebook.

## Scope

No actual resumes or personal records are used. The demo is not a hiring or rejection policy.

This notebook is a fresh educational reimplementation of the project idea. It does not include copied tutorial code, credentials, or saved results.
