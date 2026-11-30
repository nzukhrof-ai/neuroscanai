# NeuroScanAI

Final year project, group S26CS005, University of Central Punjab. Supervisor: Dr. Ghulam Mustafa.
Team: Zukhrof Naveed (models), Sana Shahzad (web application), Ayesha Tariq (literature and documents).

NeuroScanAI takes a brain MRI, traces the tumor, names its type, writes a report with a local LLM, and then **checks** the report's size and position statements against the tracing. Each statement is marked supported, contradicted or cannot be checked.

## Pipeline
MRI -> cleaning -> tracing model (U-Net) -> square crop around the outline -> naming model (ResNet50, calibrated confidence) -> facts card (goes only to the verifier) -> knowledge base (FAISS) -> local LLM report writer (never sees the outline, size or position) -> claim extractor -> verifier -> PDF with a status per statement.

## Status (honest)
| Part | Status |
|---|---|
| 2D data: Figshare, patient-level 5-fold split, cleaning rule | Built (Sprint 3) |
| 2D naming model, ResNet50 with calibrated confidence | Built (Sprint 4) |
| 2D tracing model, U-Net (resnet34 encoder) | Built (Sprint 5) |
| Crop-then-name pipeline and picture-source analysis | Built (Sprint 6, see notebook) |
| Web application (register, login, upload, result) | Built, to be pushed by Sana |
| 3D data (BraTS 2023) | In progress (Sprint 7) |
| 3D tracing and naming, knowledge base, LLM report writer, facts card, verifier, comparison, PDF | Planned (Sprints 8 to 17) |

## Repository layout
- `notebooks/01_stage1_2d_classification_and_tracing.ipynb` - the Stage 1 (2D) work, run in Google Colab
- `src/` - code moved out of the notebook as the project grows
- `docs/` - Phase documents and diagrams
- `data/` - dataset instructions (data is not committed)

## Workflow
One branch per user story (for example `feature/US-17-3d-tracing`), small commits that name the story (`feat: US-17 add 3D tracing training script`), a pull request reviewed by another member, then merge to `main`. The task board is Jira, project NUER.

## Note on history
This repository was created on 1 Dec 2026. Earlier work was kept in Colab and Google Drive and is committed here as the first import.
