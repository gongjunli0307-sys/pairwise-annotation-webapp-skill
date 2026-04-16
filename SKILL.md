---
name: pairwise-annotation-webapp
description: Build or adapt Gradio-based pairwise annotation websites for human dataset labeling. Use when Codex needs to create, refactor, or document an annotation tool with login, per-annotator dataset assignments, versioned task bundles, resume-from-progress behavior, hidden duplicate/trap quality control, and post-annotation agreement analysis for A/B comparisons.
---

# Pairwise Annotation Webapp

Build the annotation system around a versioned task bundle, not hardcoded UI state. Keep config, task generation, app filtering, and analysis on the same schema so changes such as annotator assignments or dataset scope do not drift apart.

## Quick workflow

1. Clarify the labeling unit.
   For this pattern, the canonical unit is one source-conditioned pairwise comparison:
   `IR + VIS + fused_A + fused_B -> choose A or B`.
   If the new project needs ranking, scalar scoring, or segmentation masks, adapt the task schema first.

2. Define the config layer before touching UI.
   Put datasets, annotators, passwords, active task version, sampling ratios, and assignment rules in one config module.
   Expose helpers such as:
   - `get_assigned_datasets(annotator_id)`
   - `get_dataset_annotators(dataset_name)`
   - `get_active_tasks_path()`
   - `get_active_annotations_dir()`

3. Generate tasks as a separate offline step.
   Produce a versioned JSON bundle such as `tasks_v4_6annotators.json`.
   Keep shared real/trap tasks on common `task_id`s and use `assigned_annotators` to control visibility.
   Keep hidden duplicates annotator-private with `for_annotator`.

4. Build the app around three states.
   Use `Login -> Homepage -> Annotation`.
   Show only the assigned datasets on the homepage.
   Resume from existing annotations automatically and keep the first unfinished task as the default cursor.

5. Save annotations in version-scoped directories.
   Write to `annotations/<task_version>/<annotator_id>/<dataset>.json` so old rounds do not mix with the active run.

6. Keep analysis tied to the same task version.
   Load only the active task bundle and only the active annotation directory.
   Compute trap accuracy, intra-rater consistency, majority vote, agreement breakdown, and Fleiss' kappa from each task's assigned annotators.

7. Plan deployment for image-heavy traffic.
   If annotators are far from the host machine, prioritize moving the app closer to them or serving compressed display images.
   Cross-border access is often a bigger bottleneck than frontend code.

## What to preserve

- Preserve one source of truth for annotator assignments.
- Preserve stable `task_id`s for shared tasks so majority vote and agreement metrics align.
- Preserve deterministic task generation with a version label and random seed.
- Preserve QC inserts:
  - trap tasks for correctness checks
  - hidden duplicates for intra-rater consistency
  - randomized A/B swapping for position-bias control

## What to adapt

- Swap the domain-specific image paths and dataset discovery logic.
- Replace the pairwise prompt copy, scoring labels, and QC heuristics as needed.
- Adjust sampling rules and per-dataset coverage without changing the shared schema contract.

## References

- Read [references/architecture.md](references/architecture.md) for the reusable file layout, task schema, app behavior, analysis metrics, and deployment lessons taken from the IVIF annotation project.
