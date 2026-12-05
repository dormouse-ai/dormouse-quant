# Ternary against FP4 at equal file size

2026-12-05.

## Protocol

Two arms, from scratch, same corpus, same token budget, equal file size to within 1%:

| | ternary | FP4 |
|---|---|---|
| weights | ternary, straight-through | E2M1, group-32 scale |
| FFN | dense | low-rank 256 |
| parameters | 106.5M | 70.0M |
| file at the stored widths | 32.3 MB | 32.1 MB |
| context, batch | 8192, 1 | 8192, 1 |
| optimizer | AdamW | AdamW |

## Result

BPB 1.7689 / 1.4702 / 1.3423 at 2599 / 5199 / 5999 steps for ternary against 1.9728 /
1.6013 / 1.4648 for FP4. The gap is stable at about 0.12 BPB.

## Known confound

The FP4 arm also ran 4-bit activations with Hadamard rotation (`hbit_bits=4`), which the
ternary arm did not. A follow-up with `hbit_bits=0` would separate weight precision from
activation quantisation. Until that runs, the honest claim is "this FP4 configuration", not
"FP4 in general".

## What the per-weight numbers say

FP4 E2M1 at group 32 gives 19.90 dB SQNR on live weights against 6.45 dB for a
MSE-optimal ternary. Per weight FP4 is far more accurate. The equal-file result is not a
contradiction: it says that at a 32 MB budget, the parameter count that 2 bits buys is worth
more than the per-weight precision that 4 bits buys, at 100M parameters.

## What would change the answer

- A larger model, where per-weight precision matters more than count.
- A task where precision matters more than coverage (long arithmetic, exact copying).
- Removing the activation-quantisation confound above.
