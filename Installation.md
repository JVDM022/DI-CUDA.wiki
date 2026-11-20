# Kamiak DI installation

Kamiak DI runs on your computer and sends GPU indexing jobs to Kamiak.

## Requirements

- Python 3 with Tk support for launching from source.
- Operating system OpenSSH clients (`ssh` and `scp`).
- A working Kamiak account and authentication. Run `opkssh login kamiak` first.
- The project's HPC environment and scratch-enabled launcher already installed
  under `~/kikuchipyCUDA` on Kamiak. Follow [[Kamiak-Workflow]] for cluster setup.

## Launch from the project checkout

- macOS: open `desktop/Kamiak DI.app` while keeping it in that folder, or use `desktop/Kamiak DI.command`.
- Windows: double-click `desktop/Kamiak DI.cmd`.
- Terminal: from the repository root, run `python3 desktop/kamiak_di.py`.

Top-level `Kamiak DI.command` and `Kamiak DI.cmd` wrappers are also provided by
the cleanup changes once committed and pushed.

## Upload and submit

Enter your Kamiak username, choose ANG and UP1 files, and assign phase- and
voltage-matched SHT masters. Clear **Compare two phases** for a single-phase ANG.
Review NPA and phase assignments, then choose **Upload and submit**. The
confirmation specifies one GPU and two hours per phase at 1° sampling.

Keep the app open until it reports the remote scan folder and job IDs. It reports
upload/submission activity; use the monitoring/download commands in
[[Kamiak-Workflow]] to follow the jobs and retrieve results. Two-phase runs have
a dependent merge job that must finish before combined outputs are used.

Existing portable Kamiak packages bundle Python/Tk and the SHT database. Extract
the full Windows ZIP before launching its EXE. They still require local SSH
access and the installed remote pipeline. No package was rebuilt during cleanup.
