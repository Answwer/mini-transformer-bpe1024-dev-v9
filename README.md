# Mini Transformer BPE 1024 Development v9

This repository contains the second experiment group for the expanded
Shakespeare corpus: a new 1024-token BPE tokenizer, a work-level
development-validation split, and a Transformer language model trained from
scratch.

## Experiment boundary

The v5 model is a read-only comparison baseline. It is not loaded as a parent
checkpoint because its 512-BPE token ids are incompatible with the 1024-BPE
vocabulary. This experiment has its own Kaggle Notebook, output directory, and
checkpoint directory.

- v5 baseline best checkpoint SHA-256:
  `256775abb523fea7d663908431272aba8aaaf0a43f335eb382d4020459f42b2a`
- Expanded corpus: `data/expanded/dataset-expand.txt`
- Official split: `data/expanded/format_report.json`
- Development split: `data/expanded/development_manifest_v9.json`
- Checkpoints: `checkpoints/v14_bpe1024_development_v9`

The development manifest moves three works from the official train split into
`development_validation`. The official validation and test works remain
unchanged. The 1024-BPE vocabulary is fitted only on the remaining train
works. Checkpoint selection uses official validation loss plus 0.5 times the
development-validation loss. Official test is evaluated only after training.

## Run locally

```text
python -m unittest discover -s tests -t . -v
python scripts/train_v14.py --config configs/v9_bpe1024_development.yaml
python scripts/evaluate_v14.py --checkpoint checkpoints/v14_bpe1024_development_v9/best.pt --expanded data/expanded/dataset-expand.txt --report data/expanded/format_report.json --development-manifest data/expanded/development_manifest_v9.json --old-data data/tiny_shakespeare.txt --seeds 7,17,29
```

The Kaggle GPU run is the authoritative training result. The v5 baseline is
compared using the same evaluation script and fixed prompt protocol.
