# PLACE_VPR_AnyLoc

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 1).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | public pretrained weights, inference only |
| Data | KITTI-MOTS frames + KITTI tracking OXTS positions (test sequences 0013-0020) |
| Verdict | **pass** - above the global-average descriptor |
| Metric | recall@1 (5 m) = **0.9836** (reference: chance / trivial baseline = 0.9742) |
| Compute | 0.02 GPU-h on one RTX 4090, seed 777 |


## Notes

DINOv2-S, VLAD K = 32 (k-means on 576 train frames); 854 query / 854 database

## Method and Workshop deviations

See the docstring at the top of `code/place.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/place.py --model anyloc
python - <<'EOF'
import json; print(json.load(open("runs/place_anyloc/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
