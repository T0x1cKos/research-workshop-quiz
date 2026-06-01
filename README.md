# Research Workshop CSAI — Knowledge Quiz

An interactive, self-contained practice quiz for the Research Workshop (CSAI) exam.
Everything lives in a single `index.html` file (no build step, no dependencies).

## Live site

Once GitHub Pages is enabled, the quiz is available at:

```
https://<your-username>.github.io/research-workshop-quiz/
```

## Study modes

- **Mock exam only** — the questions from the mock paper (same format & difficulty).
- **Full practice set** — every question across all topics.
- **Bonus practice** — extra questions built from the study notes.
- **ML Pitfalls (Lones 2024)** — RIGHT/WRONG questions on avoiding common ML pitfalls.
- **Term test** — definition questions covering every key term in the notes + both ML-pitfalls PDFs.
- **Big-paragraph scenarios** — long, dense case-study questions in the mock-exam style.
- **Hard questions** — only the tricky ones (traps, multi-select, leakage).

Options: shuffle question order, and instant feedback with explanations after each question.

## Run locally

Just open `index.html` in any browser, or serve it:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Topics covered

Experimental design, hypotheses & statistics, data leakage, ML evaluation & metrics,
model comparison, fairness/XAI/reproducibility, research questions, academic writing,
and method-section structure.
