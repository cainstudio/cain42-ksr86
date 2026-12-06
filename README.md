# KSR-86 — scaling the synthesized repair does not close the gap

**AGI: NOT ESTABLISHED · RSI: EXPERIMENTAL · LEVEL E: NOT ESTABLISHED**

Owner directive: **compute unconstrained; the bar is beating the hand-written human rule.** The preregistration
was amended to v2 before any lineage completed (no data seen).

## Three pre-registered bars, all missed

| bar | target | observed | verdict |
|---|---|---|---|
| repair the hard class | ≥ 50% | **17.4%** (KSR-85: 13.3%) | FAIL |
| move held-out capability | ≥ +0.05 | **+0.024** (Holm 0.059) | FAIL |
| beat the human rule | +0.05, p<0.05 | **−0.005** (p=0.11) | FAIL |

Repair is statistically identical to the hand-written rule (17.4% vs 16.6%, p=0.47). Compute ratio 0.877× —
reported, not gating.

## Why

The residual failures need an argument term that is a **missing operator**, not a deeper composition of the
operators that exist. Scaling the basis (12→24 sampled terms, 8→20 pairs) adds ~4 points of repair and nothing
at the capability level.

## Verify

```bash
python3 -I verify_ksr86_offline.py .   # 18/18
```

Merkle `365ef1e8…` (see `MERKLE_ROOT.txt`), seal OMEGA-000002019, tamper 7/7 rejected. External novelty and
reproduction remain **PENDING**.
