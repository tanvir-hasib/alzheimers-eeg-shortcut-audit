# Published results

Summary tables from the runs reported in the manuscript, rounded as the notebooks displayed them. The first two digits give the notebook. Intervals are 95% bootstrap confidence intervals. The tables contain no data on individual people.

| File | Content |
|---|---|
| `03_file_properties.csv` | AUC of single file properties and demographics |
| `03_five_versions.csv` | AUC for the five versions of each dataset |
| `04_within_dataset.csv` | Corrected cross-validated AUC and range for shuffled diagnoses |
| `04_transfer.csv`, `04_transfer_by_country.csv` | Transfer between ds004504 and BrainLat |
| `04_demographics.csv` | Value of the EEG score beyond demographics |
| `04_network_vs_bandpower.csv` | Shallow network minus band power |
| `04_band_differences.csv` | Standardised AD-control differences per band |
| `05_transfer_networks.csv`, `05_comparison_with_bandpower.csv`, `05_within_dataset.csv` | EEGNet, Conformer and CBraMod |
| `06_amplitude_alone.csv`, `06_pairs.csv`, `06_three_groups.csv` | FTD files and the noise test in BrainLat |
| `06_robustness.csv`, `06_intervals_with_training_resampled.csv` | Robustness of transfer |
| `07_processing_notes_summary.csv` | Processing notes in the BrainLat headers |
| `07_ftd_control.csv`, `07_adjusted.csv` | AD models applied to FTD patients |
| `09_*.csv` | Additional analyses, tables of notebook 09 |
| `10_band_power_change.csv`, `10_transfer.csv`, `10_within_dataset.csv`, `10_edge_error.csv` | Filtering of segments against filtering of the whole recording |
| `10_channels.csv`, `10_regions.csv`, `10_information.csv`, `10_scrambled.csv`, `10_influence.csv`, `10_temporal_followup.csv` | Source of the 30-45 Hz result |
| `10_amplitude_and_noise.csv` | Amplitude itself against a classifier trained on noise |

In `03_five_versions.csv`, the band-power rows for version 4 (1-30 Hz) still include a 30-45 Hz band. The corrected values are in `04_within_dataset.csv` (ds004504, BrainLat) and `09_corrected_four_bands.csv` (all three) and are the ones used in the manuscript. A `p` of 0.0 means below 0.001.
