# KikuchiCUDA

EBSD dictionary indexing with a local Indexing Studio app and a separate Kamiak/HPC workflow.

## Start here

- **Local indexing:** [[Installation]], then [[Local-Indexing-Workflow]].
- **Results:** [[Outputs-and-Quality]].
- **Troubleshooting and resume:** [[Troubleshooting]].
- **Cluster workflow:** [[Kamiak-Workflow]] preserves the previous wiki home page.
- **Release:** [v0.1.0](https://github.com/JVDM022/DI-CUDA/releases/tag/v0.1.0).

The local app supports UP1/UP2 patterns, ANG calibration/scan coordinates, EMsoft/project-native master H5 and supported SHT reconstruction. It provides preprocessing previews, automatic CUDA detection, a CPU path, batch progress, pause/resume, and indexed ANG/orix H5 exports.

See [[Validation-and-Limitations]] for the implementation checks and practical limits. The local app and the Kamiak launcher are separate tools; existing Kamiak packages are not Windows builds of Indexing Studio.

[Source and project map](https://github.com/JVDM022/DI-CUDA/tree/v0.1.0) · [Detailed app guide](https://github.com/JVDM022/DI-CUDA/blob/v0.1.0/app/README.md) · [HPC guide](https://github.com/JVDM022/DI-CUDA/blob/v0.1.0/docs/HPC_GUIDE.md)
