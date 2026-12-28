# SemiSL_LongTail_DASO

<!-- registry:begin (Physical AI Model Taxonomy & Registry v1.3, 13.5) -->
| Registry field | Value |
| --- | --- |
| Primary function | `perception.observed_attribute` |
| Learning paradigm (method) | semi_supervised |
| weights_origin | workshop (trained here) |
| evidence_level | smoke |
| S verdict | **pass**, seed repeats 1/4 pass (see table below) |
| Training / inference / checkpoint / functional validation | S check only / not_tested / not published / not_tested |
<!-- registry:end -->

Part of the *Physical AI* model library of **Statera-Workshop** (PAI-SG Phase 3).

| | |
| --- | --- |
| Check level | **S - first-pass check**: the model runs and converges on a small benchmark under a short fixed budget. Not a performance claim; the detailed verification follows later. |
| What was run | trained here (short fixed budget) |
| Data | Crop36-LT (imbalance 10), 10 % labelled |
| Verdict | **pass** - converged, above the reference |
| Metric | balanced test top-1 (36 classes, long-tailed training) = **0.7964** (reference: chance / trivial baseline = 0.7903) |
| Training loss, first 10 % → last 10 % | 0.67232 → 0.0135 |
| Compute | 0.044 GPU-h on one RTX 4090, seed 777 |
| Seed repeats (778-781) | 1/4 pass |

![training loss](results/curve.png)

## Notes

DASO (Oh et al. 2022): pseudo-label = blend of the linear prediction and a semantic prediction (cosine to EMA class prototypes of labelled features, T 0.3), semantic weight v_k = sqrt(n^_k / max n^) from the EMA pseudo-label counts; Crop36-LT: 1044 labelled (max 71 / min 7 per class), 9529 unlabelled, 4000 steps; seed 777

## Method and Workshop deviations

See the docstring at the top of `code/b5.py`: it names the paper, what is implemented, and every simplification.

## Run

```bash
# 1. data (see code/prep_*.py where present), 2. the check:
python code/b5.py --model daso
python - <<'EOF'
import json; print(json.load(open("runs/semib_daso/result.json")))
EOF
```

`code/common.py` holds the shared logger, the S pass rule and the reference metrics.

## Licence

Code of this repository: MIT (see LICENSE). Pretrained weights, datasets and third-party code that the scripts
download keep their own licences; check them before redistribution or commercial use.
