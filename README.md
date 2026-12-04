# GhostLab and GhostLab II

Open research materials for studying televised ghost-encounter narratives and the boundaries of human–AI agency attribution.

This repository preserves GhostLab I. GhostLab II is a separate local research project whose working files are not included in this repository. GhostLab I analyzes coded Thai television encounters from “Man vs Ghost” (*Kon Uat Phee*). GhostLab II extends that cultural foundation with a controlled agent-framing experiment, a governance-gated analysis plan for released human–AI conversations, and a cybernetic account of expressed human–ghost–AI interaction.

## Research status

The current artifact is `PARTIAL_RESEARCH` and is not ready for owner upload.

- GhostLab I contains 236 cleaned coded cases across 25 fields.
- Study II contains 720 planned synthetic cells and 719 valid outputs across 48 complete primary families.
- The frozen primary AI-frame minus ghost-frame intentionality estimate is −2.9167 percentage points, with bootstrap 95% CI [−5.8333, −0.8333] and sign-flip p = 0.0584.
- The complete-factorial sensitivity estimate is −2.9787 percentage points with p = 0.0612.
- Study III processed zero human conversations. The filtered WildChat analysis remains blocked because public access and licensing do not establish project-specific institutional ethics clearance or owner authorization for this secondary analysis.
- The ACM candidate compiles to 7 pages: 5 main-content pages and 2 reference pages. All pages were rendered at 220 DPI or higher and inspected.
- Automated validation currently reports 6 passed tests.

Synthetic model outputs are not human evidence. Expressed stance is not treated as private belief, and observational conversational association is not presented as causal influence. No human records, paid APIs, new participants, model weights, or external submission are included in this repository workflow.

## GhostLab I materials

- [Original paper](GhostLab_Paper_Revised_IAFOR.pdf)
- [Coded dataset](Revised-data.xlsx)
- [Analysis package](analysis_package/)
- [Citation record](CITATION.cff)
- [License](LICENSE.md)

Load the preserved workbook with its documented header row:

```python
import pandas as pd

df = pd.read_excel("Revised-data.xlsx", header=3)
df = df.dropna(axis=1, how="all").dropna(how="all")
print(df.shape)  # (236, 25)
```

## GhostLab II (local working files)

The paths below describe local working files and are not available in this repository. Results and submission materials remain subject to review.

The controlling protocol is [GhostLab_II_METHODOLOGY.md](GhostLab_II_METHODOLOGY.md). New work is namespaced under [ghostlab2/](ghostlab2/).

Important locations:

- `ghostlab2/src/` — acquisition, coding, frozen Study I/II analysis, governance-gated Study III logic, synthesis, and figure scripts.
- `ghostlab2/protocol/` — locked analysis configuration, codebook, and amendments.
- `ghostlab2/results/` — frozen aggregate results, audits, and claim traceability.
- `ghostlab2/figures/` — publication figures, source data, descriptions, and provenance manifests.
- `ghostlab2/literature/` — search strategy, verified reference registry, closest-work matrix, theory, governance audit, and claim-to-reference matrix.
- `ghostlab2/revisions/revision-2026-12-04-v3/` — versioned manuscript source, bibliography, reports, and rendered previews.
- `ghostlab2/deliverables/CHI2027_SRC_FINAL/` — separated PCS preparation, owner actions, editable source, and private validation materials.
- `ghostlab2/deliverables/GhostLabII_CHI2027_FINAL_HANDOFF.zip` — private handoff archive; it contains no raw human records or model weights.

Run the permitted local pipeline from the repository root:

```powershell
python ghostlab2/src/run_all.py
```

The pipeline reuses frozen local synthetic outputs when available and fails closed at the human-data governance gate. It does not transmit human records, recruit participants, submit to PCS, sign documents, or push to upstream.

## Final research artifacts

The current private candidate and owner materials are versioned under `ghostlab2/deliverables/CHI2027_SRC_FINAL/`:

- [Compiled manuscript candidate](ghostlab2/revisions/revision-2026-12-04-v3/reports/GhostLabII_SRC_REVISED.pdf)
- [Editable LaTeX source ZIP](ghostlab2/deliverables/CHI2027_SRC_FINAL/05_EDITABLE_SOURCE/GhostLabII_LaTeX_Source.zip)
- [PCS copy-paste metadata](ghostlab2/deliverables/CHI2027_SRC_FINAL/02_PCS_METADATA/PCS_COPY_PASTE.md)
- [PCS checklist](ghostlab2/deliverables/CHI2027_SRC_FINAL/02_PCS_METADATA/PCS_CHECKLIST.md)
- [Submission readiness checklist](ghostlab2/deliverables/CHI2027_SRC_FINAL/04_OWNER_ACTIONS/SUBMISSION_READINESS.md)
- [Human approvals and student-proof request](ghostlab2/deliverables/CHI2027_SRC_FINAL/04_OWNER_ACTIONS/)
- [Private QA and evidence ledger](ghostlab2/deliverables/CHI2027_SRC_FINAL/06_PRIVATE_QA/)
- [Final private handoff ZIP](ghostlab2/deliverables/GhostLabII_CHI2027_FINAL_HANDOFF.zip)

These are not evidence of submission. `READY_FOR_OWNER_UPLOAD` remains `NO` until authentic student-status proof, authorship and affiliation confirmation, ethics/data-use authorization, final AI-use disclosure, and owner review are complete. The official CHI 2027 SRC page should be checked again immediately before any upload because its displayed deadline state has been inconsistent.

## Reuse and credit

GhostLab I materials are available under [LICENSE.md](LICENSE.md), with attribution required. Please credit Taechasith Kangkhuntod as the main creator and preserve the existing GhostLab I attribution.

Suggested citation:

> Kangkhuntod, T., Miankamnerd, K., & Thongchai, C. (2026). *GhostLab: Understanding Sociocultural Patterns and Psychological Factors of Human and Ghost Co-Interactive Existence in Thailand Context through the “Man vs Ghost” (Kon Uat Phee) Program*. GhostLab open research repository.

Please read [CONTRIBUTING.md](CONTRIBUTING.md) before proposing changes. GhostLab I is preserved; GhostLab II changes must remain reproducible, provenance-backed, and explicit about governance limits.
