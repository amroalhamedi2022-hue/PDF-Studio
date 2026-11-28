# PDF Studio — Big Boss handoff

Snapshot 2026-11-28. Documentation only; README/open PR metadata reviewed, not full code audit or fresh CI/device certification.

## Product and constraints
Offline PDF processing, OCR, editing/reconstruction and large-document workflows for Android/Windows. No APK/EXE before final acceptance gate.

## Observed development checkpoint
PR #2 78f4a55b141d460f961ba522f75341bd0e5759c8 B01 inspection/extraction/merge stacked on #1 e1df77893a401ecc09492c033d8aaa0d52a462df B00 foundations/49-feature plan.

## Authoritative plans and evidence
docs/PDF_Studio_Master_Execution_Plan_v1.md (foundation PR); PR #1/#2.

## Execution sequence and acceptance
1. Preserve B00 acceptance matrix; reconcile B01 core with corruption/limits tests. 2. Implement page manipulation, annotations, search/OCR, reconstruction and export incrementally. 3. Test encrypted/large/corrupt docs, mixed Arabic/English, text accuracy, render fidelity and resource limits. 4. Test real Android and Windows before packaging; avoid duplicating AquaWord native editor.

## Build and test
Use branch source-only tests and project matrix; no early APK/EXE. User documents stay private.

## Resume procedure
Read AGENTS.md if present, original plans, current default branch, open PR heads/base/ancestry, exact SHA Actions and artifacts; compare against this snapshot. Choose newest compatible cumulative implementation, never overwrite newer changes. Record completed / remaining / blocked with exact commit and test evidence. Work in substantial nonduplicate batches; build at meaningful milestones, not each change. Before publishing, check package/version/signing continuity, licenses, offline/privacy policy and real-device acceptance where applicable. Do not infer completion from PR title or CI alone.

## Private handoff boundary
Owner-only material (keys, passwords, private data, ROMs, personal documents, original restricted assets) stays outside GitHub in access-restricted owner storage. Consult the private Big Boss Drive register. No secret values or private links are included here. If missing, record blocker; do not generate replacement keys for installed apps.

## Cross-project law
A lot of work to reach our goal as perfect as possible and as masterpiece as possible at best time. Master functionality in a masterpiece app. Evidence over claims; optimize time/cost; no duplicated work.
