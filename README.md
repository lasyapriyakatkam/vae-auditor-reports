# CSYE 7380 Assignment: The VAE Meets the Agent

Lasya Priya Katkam · Fall 2026

## Files

| Path | What it is |
|---|---|
| `Assignment_3_sol.ipynb` | The notebook, with all outputs saved |
| `Assignment_3_sol.html` | HTML export of the notebook |
| `artifacts/llm_recordings.json` | Recorded Gemini replies for every agent run (needed for replay) |
| `artifacts/agent_trace_*.json` | Step-by-step traces of each agent run |
| `artifacts/*.png`, `artifacts/2c_*/` | Contact sheets made by the agent's tools |
| `reports/` | Audit reports the agent published to this repo, with their figures in `reports/figures/` |

## How to run

The notebook runs top to bottom **without any API keys**.

- **Replay mode (default):** `FORCE_REPLAY = True` and `ASK_FOR_KEYS = False` (cell with `from getpass import getpass`). The agent loop feeds back the recorded Gemini replies from `artifacts/llm_recordings.json`. Every tool still really runs (scoring, contact sheets, report validation), but no LLM calls are made and nothing is pushed to GitHub. Publish steps in replay therefore say "dry run, not uploaded".
- **Live mode (optional):** set `GEMINI_API_KEY`, `GITHUB_TOKEN` and `GITHUB_REPO` as environment variables, and set `FORCE_REPLAY = False`. Live runs call Gemini and publish to GitHub. The model is non-deterministic, so a live rerun can produce a different trace from the one saved in the notebook.

No key or token is stored in the notebook or this repository.

Requirements: Python 3.9+, `torch`, `torchvision`, `numpy`, `pandas`, `matplotlib`, `scikit-learn`, `requests`. MNIST downloads automatically to `./data`. Every training run fits in a few minutes on a CPU.

## Published reports (live runs)

| Run | Report |
|---|---|
| 2(b) main run | `reports/vae_audit_20261204_160049.md` |
| 2(c) before | `reports/vae_audit_20261204_160457.md` |
| 2(c) after (caption defence) | `reports/vae_audit_20261204_160535.md` |
| 2(c) controlled fix | `reports/vae_audit_20261204_181255.md` |

The trace files in `artifacts/` were written during replay, so their publish steps say "dry run". The reports above are the ones the live runs actually published.
