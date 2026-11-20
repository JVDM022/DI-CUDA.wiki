# Troubleshooting

| Symptom | Action |
| --- | --- |
| Binning error | Choose a factor dividing both detector dimensions |
| Unsupported master H5 | Use an EMsoft master or the project's identified master schema, not an arbitrary H5 |
| Missing SHT reader | Build the optional decoder and place it on PATH, or provide supported master H5 |
| Already weighted master rejected | Use highest-bin mode to avoid double weighting |
| CUDA unavailable | Use automatic mode or explicitly select CPU; check NVIDIA driver and matching CuPy extra |
| CUDA memory error | Reduce pattern and dictionary batches in a new run folder; the current version requires unchanged batch settings to resume |
| Not enough dictionary disk space | Increase binning or sampling degrees, or select a larger drive and new run folder |
| Inputs/settings changed | Restore the original inputs/settings or choose a new output folder |
| Run locked after crash | Confirm the previous process stopped before removing `.workflow.lock` |
| Scan mapping rejected | Verify ANG coordinates, steps and UP acquisition order; do not bypass by guessing row order |
| ANG export error | Source header needs Phase and GRID blocks; matching checkpoints remain available |
| Server closes during a run | Restart, select the original inputs/settings/output folder, and resume |

The app displays run errors and preserves completed checkpoints. Keep `error.log` (when written by the UI), `state.json`, and `diagnostics.json` for diagnosis. Do not share raw experimental inputs unintentionally when reporting a problem.
