# Shortcut audit of public Alzheimer's EEG datasets

Code and result tables for the manuscript

> **Recording differences between patients and controls inflate Alzheimer's disease classification in public EEG datasets**
> Tanvir Hasib, Mir Khalid Hassan and Md. Shaharear Refat
> Faculty of Computing and Informatics, Multimedia University, Malaysia
> Submitted to *Journal of Neural Engineering*

## What this study asks

Models often separate people with Alzheimer's disease (AD) from healthy controls almost perfectly in public EEG datasets. We tested how much of this can come from differences between patient and control *files*, and whether any signal is left that works in a second dataset.

![Study design](images/design.png)

## Main findings

- **Random noise is enough in two of three datasets.** Noise that keeps only each person's signal amplitude separates AD from controls with an AUC of 1.00 in BrainLat and 0.98 in the Figshare dataset. In ds004504 it does not (0.42, averaged over 50 sets of noise).
- **BrainLat patient and control files have different processing histories.** Patient recordings have about 16 times the power of control recordings.
- **Amplitude is not the only mark.** At 30-45 Hz, a network that sees six temporal channels separates both AD and frontotemporal dementia (FTD) files from control files in BrainLat (AUC 1.00 for both), but not from each other (0.53). Power also falls more steeply above 30 Hz in both patient groups. This points to a filter difference.
- **A moderate signal remains.** With amplitude removed and frequencies limited to 1-30 Hz, a band-power model trained on ds004504 reaches an AUC of 0.81 in BrainLat, and 0.88 in the other direction.
- **Larger networks were not clearly better** than band power when tested on the other dataset.
- **The noise test has limits.** It finds amplitude differences, but not differences in filtering or artifact correction.
- **AD is separated from FTD** in BrainLat (AUC 0.81), although both groups have the same kind of files.
- **The score is not a diagnostic tool.** It was unrelated to cognitive test results, and its decision threshold did not transfer reliably.

![Noise test](images/noise_test.png)

![Upper filter edge](images/high_band.png)

![Transfer between datasets](images/transfer.png)

## Repository layout

| Folder | Content |
|---|---|
| `notebooks/` | The analysis, in the order it is run |
| `published_results/` | Summary tables reported in the manuscript |
| `data/` | Empty; see [`data/README.md`](data/README.md) for the downloads |
| `results/` | Empty; the notebooks write here |

| Notebook | Purpose | Needs |
|---|---|---|
| `01_clean_ds004504` | Our own cleaning of the raw recordings (one robustness check) | ds004504 raw files |
| `02_download_brainlat` | Downloads BrainLat EEG and checks the files | Synapse account |
| `03_file_audit` | File properties and the noise test in three datasets | all three datasets |
| `04_transfer` | Training on one dataset and testing on the other | 03 |
| `05_deep_networks` | EEGNet, Conformer and pretrained CBraMod | 04 |
| `06_ftd_and_robustness` | FTD files and nine changes to the analysis | 01 (one check) |
| `07_ftd_control` | AD models applied to FTD patients | 02 |
| `08_figures` | Figures that need the recordings | all three datasets |
| `09_additional_analyses` | Known processing differences, parts of the signal, demographics, thresholds, stability | all three datasets, 04 |
| `10_filtering_and_high_frequencies` | Filtering before or after cutting; source of the 30-45 Hz result; amplitude against noise | ds004504, BrainLat |

## How to run

```bash
git clone https://github.com/tanvir-hasib/alzheimers-eeg-shortcut-audit.git
cd alzheimers-eeg-shortcut-audit
python -m venv .venv
# Windows: .venv\Scripts\activate    Linux or macOS: source .venv/bin/activate
pip install -r requirements.txt
jupyter lab
```

1. Download the data as described in [`data/README.md`](data/README.md).
2. Run the notebooks in order from inside the `notebooks` folder. Paths are set in the first code cell of each notebook.

Finished models are saved, so a notebook can be stopped and run again. The published results were computed with Python 3.10 and PyTorch 2.8 on an NVIDIA RTX 2080 Ti. Small differences are expected on other hardware. Notebooks 03 and 05 take the longest (about 80 and 90 minutes on that machine).

## Notes on the analysis

- **Size and amplitude.** The notebooks say "signal size" where the manuscript says "amplitude": the median standard deviation over 4 s segments and channels.
- **Decision rules.** The rules for transfer, robustness and the FTD control are written at the top of each notebook. They were set before that analysis was run on the real data, but were not registered publicly.
- **Correction.** In notebook 03, the 1-30 Hz band-power features still include a 30-45 Hz band. Notebook 04 corrects this for ds004504 and BrainLat, and notebook 09 for the Figshare dataset. The manuscript uses the corrected values.
- **Additional analyses.** Notebooks 09 and 10 were planned after the main results were known. Their settings were fixed before they were run, and all results are reported. One cell of notebook 10 (section 4.5) was added after the other results of that notebook had been seen.
- **Filtering.** The main analysis filters each 4 s segment by itself. Filtering the whole recording first gives the same transfer AUCs (notebook 10).
- **Earlier work.** We had used ds004504 and BrainLat before in exploratory analyses of other EEG measures. Those analyses are not part of this study.
- **Cleaned notebooks.** These notebooks were renumbered and their paths and comments edited after the published runs. The FTD download was moved to notebook 02. The analysis settings were not changed.

## Related observation

The amplitude difference in BrainLat was also described independently in a [public code repository](https://github.com/LorDave1/openengram/pull/29) in December 2026.

## Citation and licence

Please cite the manuscript and the original dataset papers. Citation details are in [`CITATION.cff`](CITATION.cff). The code is released under the [MIT licence](LICENSE); see [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) for CBraMod. The datasets have their own terms.

This code is for research only and is not a diagnostic tool.
