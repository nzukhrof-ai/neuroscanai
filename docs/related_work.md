
# Related Work: Comparison with Published Methods (US-10)

Rule: every number is copied from the cited paper's own results table. TODO means not yet verified.

## A. Classification / segmentation methods

| Ref | Method | Task | Dataset | Split protocol | Reported metric | Link/DOI | Verified |
|-----|--------|------|---------|----------------|-----------------|----------|----------|
| [2] Reddy et al., Front. Oncol. 14:1400341 (2024) | Fine-tuned vision transformer | Classification | TODO | TODO | TODO | TODO | No |
| [4] Ali et al., Cancer Imaging 25:131 (2025) | TODO | Segmentation + classification | TODO | TODO | TODO | TODO | No |
| [5] Aamir et al., Sci. Rep. 15:17593 (2025) | TODO | Classification | TODO | TODO | TODO | TODO | No |
| [13] Wong et al., PLOS ONE 20(5):e0322624 (2025) | TODO | Classification | TODO | TODO | TODO | TODO | No |
| [14] Wang & Li, Front. Bioeng. Biotechnol. (2025) | ML methods compared | Classification | BraTS | TODO | TODO | TODO | No |
| [3] Nguyen-Tat et al., Egypt. Inform. J. 27:100528 (2024) | UNet + attention + transformers | Segmentation | TODO | TODO | TODO (Dice) | TODO | No |
| NeuroScanAI (ours) | ResNet50 on tumor crop; U-Net tracing | Classification + tracing | Figshare, 3,064 slices, 233 patients | Patient-level 5-fold CV | 94.9% slices, 97.4% patients; Dice 0.795 | this repo | Yes |

## B. Reviews (background only)

[1] Hamza & Damasevicius 2025; [6] Kaifi 2023; [17] Bouhafra et al. 2025.

## C. Report generation / RAG (no accuracy column)

| Ref | What it does | Modality | Relevance |
|-----|--------------|----------|-----------|
| [7] AutoRG-Brain | TODO | Brain MRI | TODO |
| [8] LaB-RAG | TODO | Radiology | TODO |
| [9] RadioRAG | TODO | Radiology | TODO |
| [12] BrainGPT | TODO | 3D brain CT (not MRI) | TODO |

## D. Comparability caveat

Our results use patient-level splits. Papers using random slice splits are not directly comparable.

# Related Work: Comparison with Published Methods (US-10)

Rule: every number is copied from the cited paper's own results table. TODO means not yet verified.

## A. Classification / segmentation methods

| Ref | Method | Task | Dataset | Split protocol | Reported metric | Link/DOI | Verified |
|-----|--------|------|---------|----------------|-----------------|----------|----------|
| [2] Reddy et al., Front. Oncol. 14:1400341 (2024) | Fine-tuned vision transformer | Classification | TODO | TODO | TODO | TODO | No |
| [4] Ali et al., Cancer Imaging 25:131 (2025) | TODO | Segmentation + classification | TODO | TODO | TODO | TODO | No |
| [5] Aamir et al., Sci. Rep. 15:17593 (2025) | TODO | Classification | TODO | TODO | TODO | TODO | No |
| [13] Wong et al., PLOS ONE 20(5):e0322624 (2025) | TODO | Classification | TODO | TODO | TODO | TODO | No |
| [14] Wang & Li, Front. Bioeng. Biotechnol. (2025) | ML methods compared | Classification | BraTS | TODO | TODO | TODO | No |
| [3] Nguyen-Tat et al., Egypt. Inform. J. 27:100528 (2024) | UNet + attention + transformers | Segmentation | TODO | TODO | TODO (Dice) | TODO | No |
| NeuroScanAI (ours) | ResNet50 on tumor crop; U-Net tracing | Classification + tracing | Figshare, 3,064 slices, 233 patients | Patient-level 5-fold CV | 94.9% slices, 97.4% patients; Dice 0.795 | this repo | Yes |

## B. Reviews (background only)

[1] Hamza & Damasevicius 2025; [6] Kaifi 2023; [17] Bouhafra et al. 2025.

## C. Report generation / RAG (no accuracy column)

| Ref | What it does | Modality | Relevance |
|-----|--------------|----------|-----------|
| [7] AutoRG-Brain | TODO | Brain MRI | TODO |
| [8] LaB-RAG | TODO | Radiology | TODO |
| [9] RadioRAG | TODO | Radiology | TODO |
| [12] BrainGPT | TODO | 3D brain CT (not MRI) | TODO |

## D. Comparability caveat

Our results use patient-level splits. Papers using random slice splits are not directly comparable.
