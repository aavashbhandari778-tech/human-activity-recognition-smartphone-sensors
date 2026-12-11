# Data

No data files are committed to this repository.

## UCI HAR (benchmark)

- Source: UCI Machine Learning Repository, *Human Activity Recognition Using Smartphones*, https://doi.org/10.24432/C54S4K
- Licence: CC BY 4.0
- The notebook expects a CSV export with two files, `train.csv` (7,352 rows) and `test.csv` (2,947 rows), each with 561 feature columns plus `subject` and `Activity`. Place them in this folder or upload them when the first notebook cell asks.

## Self-collected recordings (live pipeline)

Recorded with the phone page in the notebook and saved to `HAR_data/` in the user's own Google Drive. Each file holds one labelled recording with columns `ax, ay, az, gx, gy, gz` at 20 Hz. These recordings identify the participant and are not published.
