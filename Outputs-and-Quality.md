# Outputs and quality

| File | Purpose |
| --- | --- |
| `indexed.h5` | orix CrystalMap; open using `orix.io.load()` |
| `indexed.ang` | Bunge Euler angles in the EDAX TSL sample frame; source coordinates and detector/scan header |
| `quality.csv` | Coordinates, UP pattern index, inclusion, validity, NCC and score gap |
| `diagnostics.json` | Quality summary and output interpretations |
| `state.json` | Settings, hashes, checkpoint positions, energy information, device and reference-check errors |
| `checkpoint.h5` | Retained match indices/scores, validity and pattern standard deviation in UP order |
| `dictionary.npy` | Disk-backed projected dictionary retained for resume and previews |

H5 is **orix's map format**, not a vendor acquisition H5 or the EMsoft dictionary-indexing output schema. The app export differs from the separate HPC workflow's custom results schema.

ANG retains unprocessed pilot rows as unindexed. Blank/invalid patterns also remain unindexed; ANG uses zero Euler angles, phase 0 and CI -1 for these rows. The ANG IQ column contains preprocessed pattern standard deviation. CI contains the best-minus-second NCC gap for valid patterns: it is **not a calibrated confidence index**.

Phase symmetry comes from the master. When the adapter has only a default unit lattice, export retains source ANG lattice constants. Supply source phase/calibration metadata matching the master. ANG export requires source Phase and GRID header blocks.

NCC, score gap and validity support inspection; none establishes scientific orientation accuracy by itself. Review experimental/simulated pattern agreement and independently validate calibration and reference frames.
