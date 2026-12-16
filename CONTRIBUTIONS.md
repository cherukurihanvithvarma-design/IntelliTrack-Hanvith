# Hanvith Varma's contributions

IntelliTrack is a team project (Infosys Springboard, Batch 5). This repository is my copy of it,
with the full commit history. This page lists my part; the rest is my teammates' work.
The team repository is
[utukurusaisanath2006/Intelligent-Software-Defect-Tracking-System-with-Resolution-Assistance](https://github.com/utukurusaisanath2006/Intelligent-Software-Defect-Tracking-System-with-Resolution-Assistance).

## Machine learning layer (my main part)

| Work | Where |
|---|---|
| Severity suggestion (TF-IDF + logistic regression) | `ml/train_severity.py`, `services/ml_service.py` |
| Similar and duplicate ticket search | `services/ml_service.py`, `ml/evaluate_retrieval.py` |
| Re-ranking model for duplicate suggestions | `services/duplicate_ranker.py`, `ml/train_ranker.py` |
| Workload-aware auto-assignment | `services/assignment_service.py` |
| Ticket risk analysis | `services/risk_service.py`, `static/js/risk.js` |

Measured results:

- Severity model on its test set: 68.4% accuracy, macro-F1 0.395, critical recall 42.5%.
- Duplicate search on 254 held-out GitBugs pairs, ticket page: the known duplicate is in the
  top 5 for 70.1%, up from 52.8%.

## Other features

| Work | Where |
|---|---|
| Ticket transfers, including two-way hand-overs | `services/transfer_service.py`, `models/assignment.py` |
| "Guide me" walkthroughs | `services/guide_service.py`, `static/js/guide.js` |
| Similarity index: whether to give a ticket back to its earlier solver | `services/history_service.py` |
| Account deletion that keeps the audit log intact | `services/user_service.py` |
| Sprint date check and sprint deletion | `routes/sprints.py` |
| API reference generated from the code | `scripts/generate_api_docs.py`, `docs/API_REFERENCE.md` |

To see my commits: `git log --author="Hanvith Varma"`.
