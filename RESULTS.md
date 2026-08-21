# v9 Results

The v9 experiment is an independent second-group run: 1024 BPE, a locked
work-level development-validation split, and random initialization. The v5
checkpoint is a read-only comparison baseline and is not a parent model.

| Result | Expanded validation loss / PPL / BPB | Development validation loss / PPL / BPB | Expanded test loss / PPL / BPB | Old validation loss / PPL | Best step | Tokens seen |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| v5 baseline, 512 BPE | 2.347299 / 10.457 / 2.0009 | 1.824066 / 6.197 / 1.5579 | 1.999644 / 7.386 / 1.6784 | 1.913685 / 6.778 | 64,000 | 262,144,000 |
| v9 independent, 1024 BPE | 2.663134 / 14.341 / 2.0737 | 2.545898 / 12.755 / 1.9946 | 2.452331 / 11.615 / 1.8730 | 2.482651 / 11.973 | 22,000 | 90,112,000 |

The 1024-token vocabulary reduces the expanded-corpus unknown-token ratio from
v5's `0.01160888` to v9's `0.00001034`, but v9 is under-trained. It early
stopped at step 30,000 and saw 90.1M tokens, while v5 saw 262.1M. v9 is not
an active replacement for v5.

Across 5 fixed prompts x 3 seeds x raw/guarded samples, sentence termination
was 17/30 for both models. v9 had more half-sentence tails (13 vs 12),
repeated trigrams (6 vs 0), duplicate lines (11 vs 0), and speaker-label
switches (16 vs 14). The full raw and guarded generations are in the Kaggle
`development_v9_result.json` output.

- Kaggle: https://www.kaggle.com/code/answerr5/mini-transformer-bpe1024-dev-v9
- v9 best checkpoint SHA-256: `aa3c120a7a05bf19b0965d9096a0a5fedfc5bea0437d194b3ccd1bebf81a6b45`
- v5 baseline SHA-256: `256775abb523fea7d663908431272aba8aaaf0a43f335eb382d4020459f42b2a`
