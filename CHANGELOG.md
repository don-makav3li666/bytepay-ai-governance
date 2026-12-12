# Changelog

All changes to the Bytepay governance deliverables are recorded here. Dates are ISO 8601.

## 2026-12-12

### Added
- Release `deliverables-v1.0`: all six deliverable files (five PDFs plus the editable register workbook) published as release assets with stable download URLs. Each asset reports its own download count, which shows which documents are actually opened rather than just viewed.
- GitHub Actions workflow `.github/workflows/sync-release-assets.yml`: refreshes the release assets whenever anything under `deliverables/` changes, so the stable links always serve the current version.

### Changed
- README gained a Downloads section listing the stable links, alongside the existing links to the files in the repository (kept for browsing, history and diffs).

## 2026-12-05

### Added
- Deliverable 02: AI governance policy (PDF, 6 pages). Uploaded to the repository on 2026-12-01 and moved from the repository root into `deliverables/02-ai-governance-policy/` on 2026-12-05. Filename is now `Bytepay_AI_Governance_Policy.pdf`.

### Complete
- All five deliverables in the assessed set are now published: risk register (PDF and XLSX), AI governance policy, departmental roles and responsibilities, project summary, and main project report.

## 2026-11-26

### Added
- Deliverable 05: Main project report (PDF). Covers initiation, organisational and system profile, decision model, six-stage workflow, risk assessment and treatment.
- Deliverable 03: Departmental roles and responsibilities (PDF). Responsibility matrix across eleven departments and parties.
- Deliverable 04: Project summary (PDF, 4 pages), executive summary of the assessment.
- Deliverable 1a: Editable risk register workbook (XLSX, v2).

### Changed
- Deliverable 01: Risk register replaced with v2, which adds residual risk scores and corrects duplicate department entries in the controls table. The filename is unchanged, so existing links continue to work.

### Pending
- Deliverable 02: AI governance policy has not been supplied in any form yet.

## 2026-11-22

### Added
- Deliverable 01: Risk assessment register with treatment strategies (PDF v1). Six risks (101 to 106): customer privacy and data protection, false positives, false negatives, algorithmic bias, inadequate human oversight, and vendor accountability, with proposed controls, control types, responsible departments and references to NIST AI RMF 1.0 and NDPA 2023.

### Known gaps in v1
- Residual risk columns were marked TBD. Resolved in v2 on 2026-11-26.

## 2026-11-21

### Added
- Repository created to hold the Bytepay governance deliverables under version control.
- README documenting scope, the synthetic case study disclosure, framework basis (NIST AI RMF 1.0, NDPA 2023, NDPC GAID 2025, CBN regulations) and repository structure.
