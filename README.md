# Gated-ssGBLUP for selection in forest trees

**Version 1.0.0** · Jinxiong Zhang, Xuyang Shen, Hedong Xu and Dandan Ni

Companion code and aggregate results for *When do nonlinear extensions of single-step genomic prediction improve selection in forest trees?* This release covers comparisons in forest breeding populations, simulations and forward validation. The two optional model updates are a higher-order kernel and a sparse tree predictor. Their admission rules use predictions made within the training population.

Read [RIGHTS.md](RIGHTS.md) and [THIRD_PARTY.md](THIRD_PARTY.md) for rights and source credits. The numeric partition indices can be linked to the original records by someone with the same source data and row order. No original data records or individual prediction files are distributed.

## Download and verify

[Download the complete version 1.0.0 archive](https://github.com/shenxuyang58/Gated-ssGBLUP/raw/refs/heads/main/Gated-ssGBLUP-1.0.0.zip). The ZIP contains the source tree, numeric partitions, analysis scripts, article tables, figure data and aggregate verification evidence. It matches Supplemental File S2 byte for byte.

SHA-256  `3f873f5ab5c7ef67c6bc51b69e5c9f97958f1614f2f6a423892c6e176de769ee`

Extract the ZIP and open the `Gated-ssGBLUP-1.0.0` directory. With Python 3.11, run the offline check first. The optional numerical checks require the packages listed in the next command.

```sh
python -B review.py
python -m pip install -r requirements-review.txt
python -B review.py --bootstrap
python -B evidence/check.py
```

The article model is defined in `src/models/final.py` under the internal label `ssH-GRVSNN-final`. See the README inside the ZIP for the data sources, replication steps and limits of the aggregate checks. Recreating individual rankings requires access to the original records and predictions.
