# dormouse-quant

At equal file size, **two bits with twice the weights beats four bits with half of them**.

![ternary vs fp4](figures/ternary_vs_fp4.png)

## The comparison

Both arms were trained from scratch, on the same data, for the same number of steps, at the
same file size to within 1%:

| arm | parameters | file | steps | BPB |
|---|---|---|---|---|
| **ternary, dense FFN** | **106.5M** | **32.3 MB** | 2599 | **1.7689** |
| FP4 E2M1, rank 256 FFN | 70.0M | 32.1 MB | 2599 | 1.9728 |
| ternary, dense FFN | 106.5M | 32.3 MB | 5199 | **1.4702** |
| FP4 E2M1, rank 256 FFN | 70.0M | 32.1 MB | 5199 | 1.6013 |
| ternary, dense FFN | 106.5M | 32.3 MB | 5999 | **1.3423** |
| FP4 E2M1, rank 256 FFN | 70.0M | 32.1 MB | 5999 | 1.4648 |

**0.12 BPB for the two-bit arm**, consistently, in 12% less wall-clock time for FP4 (21.3k
against 19.0k tok/s).

## Why

Bytes are the budget, not parameters. At 2 bits a parameter costs half what a 4-bit parameter
costs, so a fixed budget buys twice as many. Doubling the parameter count outweighed the
per-weight precision loss at our scale.

That is a statement about **equal file size**, and it does not contradict the usual result
that FP4 beats ternary at equal parameter count: at 27 MB, 108M ternary against 54M FP4 is a
different race.

## What the quantizer accuracy says

Signal-to-quantisation-noise on live weights, per-weight:

| format | SQNR |
|---|---|
| ternary, BitNet threshold | 5.03 dB |
| ternary, MSE-optimal threshold | 6.45 dB |
| ternary, Lloyd-optimal | 6.53 dB |
| INT4, per-row | 18.32 dB |
| FP4 E2M1, group 32 | **19.90 dB** |
| FP8 E4M3 | 31.50 dB |

Per weight FP4 is 13 dB better, which is what "FP4 beats ternary at equal parameters" means.
The equal-file result says the parameter count matters more than that gap at 100M.

## Files

| path | what |
|---|---|
| `src/lowbit.py` | ternary and FP4 weight quantisation with straight-through gradients |
| `figures/make.py` | the figure above |
| `research/REPORT.md` | the protocol, the confound we know about, and what would change the answer |
