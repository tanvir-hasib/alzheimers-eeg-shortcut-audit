# Data

The EEG recordings are not part of this repository. Please download them from their original sources and follow their terms of use. The notebooks expect this layout:

```
data/
├── ds004504/          OpenNeuro ds004504, version 1.0.9
│   ├── participants.tsv
│   ├── derivatives/   cleaned files released by the authors (main analyses)
│   └── sub-001/ ...   raw files (only needed for notebook 01)
├── BrainLat/          written by notebook 02
│   ├── 1_AD/
│   ├── 2_bvFTD/
│   └── 5_HC/
└── Figshare/
    ├── AD/
    └── CONTROL/
```

| Dataset | Source | How to get it |
|---|---|---|
| ds004504 | https://openneuro.org/datasets/ds004504 | Download version 1.0.9 from OpenNeuro |
| BrainLat | https://doi.org/10.7303/syn51549340 | Run notebook 02 (needs a free Synapse account) |
| Figshare | https://doi.org/10.6084/m9.figshare.5450293.v1 | Download and unzip `dataset.zip`, then rename the folder that holds `AD` and `CONTROL` to `Figshare` |

Never commit a Synapse token or any recording.
