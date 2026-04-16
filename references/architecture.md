# Pairwise Annotation Architecture

This reference captures the reusable pattern from the IVIF annotation project in `e:\Research\image fusion iqa\annotation`.

## 1. Reusable project layout

Use a structure close to:

```text
annotation/
  config.py
  data_utils.py
  generate_tasks.py
  app.py
  analyze.py
  tasks/
    tasks_<version>.json
    sampled_images.json
  annotations/
    <version>/
      <annotator_id>/
        <dataset>.json
  results/
    <version>/
      agreement_report.json
      final_labels.json
      gold_split.json
```

Keep task generation, app loading, and analysis pointed at the same active version.

## 2. Config contract

Centralize all mutable experiment rules in `config.py`.

Typical fields:

```python
ACTIVE_TASK_VERSION = "v4_6annotators"
ANNOTATORS = [...]
ANNOTATOR_DISPLAY_NAMES = {...}
ANNOTATOR_PASSWORDS = {...}
ANNOTATOR_ASSIGNMENTS = {...}
TRAP_RATIO = 0.05
DUPLICATE_RATIO = 0.05
RANDOM_SEED = 42
SAMPLE_CONFIG = {...}
GOLD_SPLIT = {...}
```

Recommended helpers:

- `get_assigned_datasets(annotator_id)`
- `get_dataset_annotators(dataset_name)`
- `get_active_tasks_path()`
- `get_active_annotations_dir()`

Validate the assignment table on import:

- every annotator appears in display names and passwords
- every annotator has the expected number of datasets
- every dataset has the expected number of annotators

## 3. Task schema

Use one JSON bundle per task version.

Shared real task example:

```json
{
  "task_id": "v4_FMB_00012_CDDFuse_vs_DDFM",
  "version": "v4_6annotators",
  "dataset": "FMB",
  "image_name": "00012.png",
  "method_left": "CDDFuse",
  "method_right": "DDFM",
  "canonical_a": "CDDFuse",
  "canonical_b": "DDFM",
  "swap": false,
  "is_trap": false,
  "is_duplicate": false,
  "duplicate_of": null,
  "for_annotator": null,
  "assigned_annotators": ["annotator_A", "annotator_D", "annotator_E"],
  "expected_direction": null,
  "paths": {
    "ir": "Data_source/...",
    "vis": "Data_source/...",
    "left": "Fusion_result/...",
    "right": "Fusion_result/..."
  }
}
```

Trap task rules:

- keep shared `task_id`s
- set `is_trap = true`
- set `expected_direction = "left"` or `"right"`
- keep `assigned_annotators`

Duplicate task rules:

- clone the original real task
- set `is_duplicate = true`
- set `duplicate_of = <original_task_id>`
- set `for_annotator = <annotator_id>`
- optionally set `assigned_annotators = [<annotator_id>]`

Important invariant:

- Do not duplicate real/trap tasks once per annotator if you still need shared-task agreement metrics.

## 4. Task generation workflow

Split generation into deterministic offline steps.

Recommended pattern:

1. Discover common source images across all candidate methods.
2. Sample source pairs per dataset.
3. Expand each source pair into all method combinations or a balanced subset.
4. Randomize left/right display with `swap`.
5. Generate trap tasks from a proxy quality gap.
6. Generate per-annotator hidden duplicates only from the annotator's assigned real tasks.
7. Shuffle shared tasks, append duplicates, and write one versioned bundle.

The IVIF project uses:

- hybrid floor dataset sampling
- all `C(6,2)=15` method pairs per sampled image
- 5% trap questions
- 5% hidden duplicates

## 5. App behavior

The IVIF app uses Gradio with three views:

- `Login`
- `Homepage`
- `Annotation`

Key behaviors to preserve:

- login by annotator ID and password
- homepage shows only assigned datasets
- homepage progress and recommendations are computed only from visible tasks
- start annotation from the first unfinished task
- save after every click
- keep keyboard shortcuts lightweight
- use an intro modal for rating reminders before timing starts

Filtering rules in the app:

- real/trap tasks are visible when `annotator_id in assigned_annotators`
- duplicate tasks are visible when `for_annotator == annotator_id`

Progress logic:

- compute `total` from visible tasks only
- compute `completed` from annotation files filtered to visible `task_id`s
- never mix legacy task versions into the active homepage

## 6. Annotation file format

Use one file per annotator per dataset.

Example:

```json
{
  "annotator_id": "annotator_A",
  "dataset": "FMB",
  "task_version": "v4_6annotators",
  "last_updated": "2026-04-14T20:30:00",
  "total_tasks": 2507,
  "completed": 128,
  "annotations": {
    "v4_FMB_00012_CDDFuse_vs_DDFM": {
      "task_id": "v4_FMB_00012_CDDFuse_vs_DDFM",
      "dataset": "FMB",
      "image_name": "00012.png",
      "choice": "A",
      "score": 1,
      "method_left": "CDDFuse",
      "method_right": "DDFM",
      "canonical_a": "CDDFuse",
      "canonical_b": "DDFM",
      "swap": false,
      "timestamp": "2026-04-14T20:31:02",
      "duration_seconds": 4.8
    }
  }
}
```

## 7. Analysis workflow

Load only:

- `tasks_<ACTIVE_TASK_VERSION>.json`
- `annotations/<ACTIVE_TASK_VERSION>/...`

Metrics used in the IVIF project:

- trap accuracy per annotator
- Fleiss' kappa on fully completed shared tasks
- intra-rater consistency from hidden duplicates
- majority vote and agreement breakdown
- annotator-majority agreement
- position bias
- dataset-wise kappa
- deterministic source-pair split for `GoldTrain / GoldCal / GoldTest`

For shared-task metrics, use the task's `assigned_annotators`, not the number of annotation folders currently on disk.

## 8. Assignment pattern used in IVIF

The project evolved from `3 annotators x all datasets` to `6 annotators x 2 datasets each`.

Balanced example:

```text
annotator_A: M3FD, FMB
annotator_B: M3FD, RoadScene
annotator_C: M3FD, MSRS
annotator_D: FMB, RoadScene
annotator_E: FMB, MSRS
annotator_F: RoadScene, MSRS
```

Why this works:

- each annotator's workload is narrower
- each dataset still has 3 raters
- majority vote and agreement metrics remain comparable
- homepage can stay uncluttered by hiding unassigned datasets

## 9. UI and UX lessons

Useful patterns from the IVIF app:

- center the login card with true viewport centering
- turn the homepage into a task dashboard
- show a recommended dataset based on in-progress work
- keep the primary action isolated in one card
- move long rating instructions into a modal rather than a homepage wall of text

Dropdown and Gradio lessons:

- be careful with custom CSS around Gradio dropdowns
- avoid selector collisions with `role="listbox"`
- if styling dropdown overlays, target the actual overlay element rather than the input wrapper

## 10. Deployment and performance lessons

This project exposed a common bottleneck:

- app hosted on a personal computer in the US
- annotators located in China
- each task loads 4 images

Observed consequence:

- local access can feel fast
- cross-border annotators can see 30-60 second load times

Mitigations in order of impact:

1. Move hosting closer to annotators.
2. Serve pre-compressed display images for annotation.
3. Preload or cache upcoming images in the UI.
4. Keep raw high-resolution images offline if not needed in-browser.

If annotators report that US VPN access is much faster than direct domestic access, treat it as a network-path problem first, not a frontend-rendering problem.

## 11. When adapting this pattern

Keep this architecture if the new project still looks like:

- human A/B comparisons
- repeated per-item judgments
- multiple annotators
- quality-control inserts
- agreement analysis after labeling

Refactor more aggressively if the new project needs:

- segmentation polygons
- bounding boxes
- free-text rationales
- ranking more than 2 outputs at once
- scalar MOS scoring instead of pairwise choices
