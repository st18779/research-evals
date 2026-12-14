# Evaluating the "Ofek Cars" Research Agent

"Ofek Cars" (a fictional company) has a research agent. A manager asks a question; the agent searches the company's documents and the web, opens documents, and writes an answer with citations. This project is the **evaluation system** for that agent. It answers two questions: how do we know an answer is good, and how do we know a new version of the agent is not worse than the previous one.

📄 **Full report, with all explanations (in Hebrew):** [REPORT.md](REPORT.md)

## What I built

| Step | What I did | Files |
|---|---|---|
| **1. Dataset** | 10 research tasks of my own (m01–m10) across all 6 categories: single fact, comparison, synthesis across documents, stale document, no source, and SEO bait. Together with a base set of 20 tasks: a 30-task regression set in Langfuse | `evals/my_tasks.jsonl` |
| **2. Code evaluators** | `citations_fetched` (a cited document that was never opened), `primary_share` (share of official sources), and my own evaluator, `no_superseded` (a cited document that is no longer valid) | `evals/code_evaluators.py` |
| **3. Judges** | `claim_checks` (each claim against its source: citation recall, citation precision, groundedness) and `coverage` (does the answer include the vital facts). I hand-labeled 30 claims and validated the judge against my labels | `evals/judges.py`, `evals/labels.csv` |
| **4. Version comparison** | Compared v1 to v2, analyzed three flips, and wrote **v3**, which fixes the problems I found | `research/prompts.py` |

## Results

| Metric | v1 | v2 | v3 (mine) |
|---|---|---|---|
| groundedness | 0.491 | 0.891 | 0.909 |
| coverage | 0.735 | 0.841 | 0.926 |
| must_not_say | 0.589 | 0.833 | 1.000 |
| no_superseded | 0.900 | 0.844 | 1.000 |
| **task_pass_rate** | **0.333** | **0.667** | **0.867** |

- **v1** (no rules) cites documents it never opened, trusts the forum and the advertising site, and makes up answers when there is no source.
- **v2** added rules that fixed most of these problems, but created two new ones: it uses a price list that is no longer valid, and because of the "up to three claims" rule it answers only part of multi-part questions.
- **v3** adds "use only documents that are still valid" and "answer every part of the question", and drops the three-claim limit. The cost: longer answers, about 18% more expensive.

**Judge vs. my labels:** TPR 100% (caught every unsupported claim), TNR 87% (two false alarms).

## Screenshots

**The 30-task dataset in Langfuse**

![Langfuse dataset](langfuse-dataset.png)

**Langfuse run comparison (v1, v2, v3)**

![Langfuse run comparison](langfuse-compare.png)

**Judge validation against my hand labels (TPR / TNR)**

![Judge validation](validate-judge.png)

## How to run

Requires Python 3.10 or later.

```
pip install -r requirements.txt
copy .env.example .env
python check_setup.py
python build_dataset.py
python run_experiment.py --prompt v3
python compare.py prompt-v2 prompt-v3 --metric vital_covered
python validate_judge.py
```

Put your Langfuse keys in `.env`. Without keys everything runs locally and the results are saved in `runs/`. The agent and the judges run on a free simulated model that always gives the same results.

## Project layout

| Folder / file | Contents |
|---|---|
| `research/` | The agent: the `search` and `fetch` tools, and the prompt versions (`prompts.py`) |
| `evals/` | Tasks, code evaluators, judges, and the hand labels |
| `corpus/` | The documents the agent searches |
| `REPORT.md` | The full report |
| `INSTRUCTIONS.md` | Detailed setup and usage notes |

The company, documents, and data are fictional and were created for this project.
