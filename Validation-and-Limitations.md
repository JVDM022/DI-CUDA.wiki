# Validation and limitations

## Checks performed for this release

- Six workflow/UI tests passed, covering synthetic projection/indexing, pause/resume, blank patterns, partial output, mapping validation, settings rejection, run locks and initial app rendering.
- The existing unittest suite passed 29 tests, including one skipped CUDA test because NVIDIA hardware was unavailable.
- A separate CPU Ni demo reconstructed the bundled Ni 20 kV SHT master, generated four known dictionary orientations, indexed them through the project-native H5 reader, and recovered all four quaternions within 1e-5 agreement.
- Completed-results UI rendered with quality metrics and a pattern preview.
- ANG and orix H5 outputs were reopened by orix; invalid and unprocessed points remained unindexed.

These are software consistency/interchange checks. The user has also reported testing the app; no additional quantitative experimental benchmark is claimed here.

## Fidelity safeguards

CUDA projection compares sampled patterns with kikuchipy before proceeding. Matching compares sampled scores against an independent streamed CPU float64 NCC reference. CPU projection uses kikuchipy directly. Both dictionary and experimental patterns use the configured background preprocessing.

## Practical limits

The local app is single-phase and uses one CUDA device. It performs dictionary matching without orientation refinement. MC-global energy weighting is a spatially integrated approximation rather than detector-dependent weighting. SHT reconstruction does not produce an independent EMsoft H5 conversion. GPU runtime failures require intervention; CPU selection is available on resume.

Real acquired UP1/ANG/EMsoft Ni H5 datasets and NVIDIA execution were not available for the development-machine end-to-end checks. Windows has installation instructions but no newly built/tested executable. Existing Kamiak packages are separate artifacts. The local app has no remote scheduler integration; use the existing Kamiak workflow for that.

Checkpointing supports process interruption, not corrupted data or disk failure. Input mapping, calibration, phase compatibility and reference frames still require review for each acquisition.
