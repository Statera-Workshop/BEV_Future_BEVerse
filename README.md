# BEV_Future_BEVerse

<!-- registry:begin (Physical AI Model Taxonomy & Registry v2.1, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `prediction.world_dynamics` |
| Learning paradigm (method) | supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 4/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 4).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | KITTI tracking sequences, one front camera |
| Verdict | **pass** - converged, better than the constant map |
| Metric | val IoU of the vehicle area, 0.5-2 s ahead = **0.0534** (reference: chance / trivial baseline = 0.0364) |
| Training loss, first 10 % → last 10 % | 1.74614 → 0.5244 |
| Compute | 0.056 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 4/4 pass |

![training loss](results/curve.png)

## Notes

BEVerse (Zhang et al. 2022): iterative flow for the future states (warp by predicted flow, then refine) in a multi-task bird's-eye-view model. Workshop: detection heatmap as second task, no map; per step [0.083, 0.052, 0.042, 0.037], reference [0.038, 0.038, 0.037, 0.033]; with the images of other frames 0.0459; 4905 train / 813 val windows, 10000 steps, batch 6; peak VRAM 2.1 GiB; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/drive4.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/drive4.py --model beverse
python - <<'EOF'
import json; print(json.load(open("runs/drv4_beverse/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
