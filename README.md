# Ensemble streamflow dataset documentation

This repository provides documentation, basin metadata, and experiment splits
for the streamflow simulations archived at Zenodo:

Public repository: https://github.com/pjlicn/ensemble-streamflow

- Dataset: Li, P., Song, Y., Pan, M., Lawson, K., and Shen, C. (2025),
  *Streamflow Simulation Data from Differentiable HBV and LSTM Models Using
  CAMELS Datasets*. Zenodo. https://doi.org/10.5281/zenodo.16895228
- Paper: Li, P., Song, Y., Pan, M., Lawson, K., and Shen, C. (2025),
  “Ensembling differentiable process-based and data-driven models with diverse
  meteorological forcing datasets to advance streamflow simulation”,
  *Hydrology and Earth System Sciences*, 29, 6829–6861.
  https://doi.org/10.5194/hess-29-6829-2025

The numerical arrays remain on Zenodo and are not duplicated in GitHub. The
Zenodo files are the authoritative binary archive; this repository supplies the
expanded metadata needed to interpret and validate them.

## Published arrays

| File | Shape | Dtype | Date coverage | Meaning |
| --- | ---: | --- | --- | --- |
| `py999_ALL_simulations.npy` | `(6, 10, 531, 10227)` | `float64` | 1980-10-01–2008-09-30 | Temporal/all simulations |
| `py999_PUB_simulations.npy` | `(6, 3, 531, 6939)` | `float64` | 1980-10-01–1999-09-30 | Prediction in ungauged basins |
| `py999_PUR_simulations.npy` | `(6, 3, 531, 6939)` | `float64` | 1980-10-01–1999-09-30 | Prediction in ungauged regions |
| `py999_OBS.npy` | `(531, 10227)` | `float64` | 1980-10-01–2008-09-30 | Observed streamflow |
| `py999_ids.npy` | `(531,)` | `int64` | Not applicable | Basin IDs in array order |

Streamflow values are daily basin-normalized discharge in `mm/day`. Missing
values are represented by `NaN`. PUB and PUR include context data beginning on
1980-10-01; their principal evaluation window starts at index 5478
(1995-10-01) and ends on 1999-09-30.

### Simulation axes

Simulation arrays use `(model_forcing, realization_member, basin, date)`:

1. `LSTM-Daymet`
2. `LSTM-NLDAS`
3. `LSTM-Maurer`
4. `dHBV-Daymet`
5. `dHBV-NLDAS`
6. `dHBV-Maurer`

Axis 1 contains ten archived realization members for ALL and three for PUB/PUR.
These are stored realization positions; the archive does not define one common
seed-label convention across every model and experiment. Format the numeric
IDs in `py999_ids.npy` as eight-digit strings. The exact basin-axis order is
also provided in `basin_lists/simulation_basin_ids.json`.

## Evaluation scenarios

| Scenario | What changes | Basin grouping | Archive |
| --- | --- | --- | --- |
| Temporal/ALL | Training and testing periods | Same basins; no held-out basin groups | `py999_ALL_simulations.npy` |
| PUB | Held-out basins during the same period | Ten spatially stratified folds | `py999_PUB_simulations.npy` |
| PUR | Held-out regions during the same period | Seven HUC02 groups | `py999_PUR_simulations.npy` |

Each PUB/PUR training list is the exact complement of its held-out list across
all 671 CAMELS gauges. The arrays contain the 531-basin analysis subset, so
intersect a split with `simulation_basin_ids.json` before indexing an array.

The PUR groups are:

| Region | HUC02 codes | Held-out gauges |
| --- | --- | ---: |
| 1 | 01, 02 | 102 |
| 2 | 03, 06 | 109 |
| 3 | 04, 05, 07 | 109 |
| 4 | 09, 10 | 79 |
| 5 | 08, 11, 12, 13 | 87 |
| 6 | 14, 15, 16, 18 | 94 |
| 7 | 17 | 91 |

Machine-readable assignments are in `basin_lists/PUR/PUR_regions.json` and
`basin_information/gauge_information_671.tsv`.

## Repository contents

- `data_schema.json`: array dictionary, axes, dates, units, and missing values.
- `basin_information/`: metadata for all 671 CAMELS gauges.
- `basin_lists/`: 671/531 membership, exact simulation order, and PUB/PUR splits.
- `manifest/zenodo_files.json`: published file sizes and checksums.

## Citation and license

Please cite both the Zenodo dataset and the HESS article listed at the top of
this README. Citation metadata are available in `CITATION.cff`.

Repository content is available under CC BY 4.0; see `LICENSE.txt`. Author
disclosures and competing-interest information are maintained in the final
HESS article.

The original Zenodo `readme.md` remains unchanged as part of the immutable
published file set and therefore still names the discussion preprint. The final
article and this repository are the authoritative sources for updated citation
and interpretation guidance.
