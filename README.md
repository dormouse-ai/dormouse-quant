# dormouse-quant

At equal file size, dense ternary reaches **1.3423 BPB** against 1.4648 for FP4, a 0.12 BPB
gap. The trade is parameter count against per-weight precision: two bits per weight is half
the storage of four, so the same 32 MB holds more weights. Per weight, FP4 is far more
accurate.

Paper: [`paper/main.pdf`](paper/main.pdf).

![ternary vs fp4](figures/ternary_vs_fp4.png)

## Result

Both arms trained from scratch, same data, same steps, same file size to within 1%:

| arm | parameters | file | steps | BPB |
|---|---|---|---|---|
| **ternary, dense FFN** | **106.5M** | **32.3 MB** | 2599 | **1.7689** |
| FP4 E2M1, rank 256 FFN | 70.0M | 32.1 MB | 2599 | 1.9728 |
| ternary, dense FFN | 106.5M | 32.3 MB | 5199 | **1.4702** |
| FP4 E2M1, rank 256 FFN | 70.0M | 32.1 MB | 5199 | 1.6013 |
| ternary, dense FFN | 106.5M | 32.3 MB | 5999 | **1.3423** |
| FP4 E2M1, rank 256 FFN | 70.0M | 32.1 MB | 5999 | 1.4648 |

The gap narrows from 0.204 BPB at 2599 steps to 0.123 at 5999. At the final checkpoint it is
0.12 BPB. The FP4 arm ran about 12% faster in wall-clock (21.3k against 19.0k tok/s), so the
comparison is not throughput-matched.

## Per-weight accuracy

Signal-to-quantisation-noise on live weights, per weight:

| format | SQNR |
|---|---|
| ternary, BitNet threshold | 5.03 dB |
| ternary, MSE-optimal threshold | 6.45 dB |
| ternary, Lloyd-optimal | 6.53 dB |
| INT4, per-row | 18.32 dB |
| FP4 E2M1, group 32 | **19.90 dB** |
| FP8 E4M3 | 31.50 dB |

FP4 is 13 dB better per weight. The equal-file result says the parameter count matters more
than that gap at 100M parameters and 32 MB.

## What this does not show

- **Not equal parameter count.** The arms hold 106.5M and 70.0M parameters. This is an
  equal-file comparison, not evidence that ternary beats FP4 at matched parameters.
- **A confound.** The FP4 arm also ran 4-bit activations with Hadamard rotation; the ternary
  arm did not. A follow-up without activation quantisation would separate weight precision
  from activation quantisation. Until it runs, the claim is about this FP4 configuration, not
  FP4 in general.
- **Scale.** One model size (about 100M), one file budget (32 MB), one corpus. At larger scale
  per-weight precision is expected to matter more.
- **The ternary training arm is not in this repository.** `src/lowbit.py` holds the binary and
  FP4 readers used in the comparison; the ternary arm lives in the training stack.

## Prior art

Low-bit weights and precision-aware scaling are established lines of work:

- *BitNet: Scaling 1-bit Transformers for Large Language Models*, Wang et al.,
  [arXiv:2310.11453](https://arxiv.org/abs/2310.11453).
- *The Era of 1-bit LLMs: All Large Language Models are in 1.58 Bits*, Ma et al.,
  [arXiv:2402.17764](https://arxiv.org/abs/2402.17764).
- *Scaling Laws for Precision*, Kumar et al.,
  [arXiv:2411.04330](https://arxiv.org/abs/2411.04330).
- *Microscaling Data Formats for Deep Learning*, Rouhani et al.,
  [arXiv:2310.10537](https://arxiv.org/abs/2310.10537).

The equal-file framing is the one from the precision scaling laws. No novelty is claimed for
ternary weights, FP4, or the observation that fewer bits buy more parameters.

## Files

| path | what |
|---|---|
| `src/lowbit.py` | binary and FP4 weight quantisation with straight-through gradients |
| `figures/make.py` | the figure above |
| `research/REPORT.md` | the protocol, the confound, and what would change the answer |
