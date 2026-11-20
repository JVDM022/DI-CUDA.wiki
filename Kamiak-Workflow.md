# KikuchiCUDA on Kamiak

This page describes the two-GPU EBSD dictionary-indexing workflow and Python/CuPy master-pattern generator. Input data and results stay in your Kamiak storage; they are not stored in the source repository.

## 1. Prepare the files

Use this layout on Kamiak:

```text
~/kikuchipyCUDA/
  KikuchiPyCUDA/                  # Conda environment
  dictionary-indexing-cuda/       # KikuchiCUDA source repository
  master-source.h5                # CrystalData + EMData/MCOpenCL/accum_z
  patterns.up1                    # Experimental EBSD patterns
  scan.ang                        # Scan coordinates and detector calibration
```

If Kamiak cannot pull from GitHub, copy changed files from your computer with `scp`. Set `LOCAL_REPO` to your local clone and `KAMIAK_USER` to your Kamiak username:

```bash
scp "$LOCAL_REPO/pyproject.toml" \
  "$KAMIAK_USER@kamiak.wsu.edu:~/kikuchipyCUDA/dictionary-indexing-cuda/pyproject.toml"
```

A `git push` updates GitHub but does not copy changes to Kamiak. Copy changes separately with `scp`, or use `git pull` on Kamiak if that host can access the repository.

## 2. Create or update the environment

From a Kamiak login node:

```bash
module load miniconda3/26.5
source "$(conda info --base)/etc/profile.d/conda.sh"
cd "$HOME/kikuchipyCUDA/dictionary-indexing-cuda"
conda env create --prefix "$HOME/kikuchipyCUDA/KikuchiPyCUDA" -f environment.yml
conda activate "$HOME/kikuchipyCUDA/KikuchiPyCUDA"
python -m pip install -e '.[hpc]'
```

If the environment already exists, activate it and run only the editable install command. Rerun it after copying an updated `pyproject.toml` so new dependencies such as Plotly are installed.

## 3. Check the allocated GPUs

Start an interactive two-GPU allocation:

```bash
srun --partition=camas --nodes=1 --ntasks=1 --gres=gpu:2 \
  --cpus-per-task=8 --mem=32G --time=00:15:00 --pty bash
module load miniconda3/26.5
module load gcc
module load cuda/12.2.0
source "$(conda info --base)/etc/profile.d/conda.sh"
conda activate "$HOME/kikuchipyCUDA/KikuchiPyCUDA"
cd "$HOME/kikuchipyCUDA/dictionary-indexing-cuda"
nvidia-smi
python -c "import cupy as cp; print('Visible GPUs:', cp.cuda.runtime.getDeviceCount())"
```

The GPU generator and matcher require a compute-node allocation; they do not run on the login node.

## 4. Run a small master-generation check

With the allocation active and `master-source.h5` in your storage folder, run a small single-energy master job. Replace `0` with the desired zero-based Monte Carlo energy index if needed:

```bash
srun --ntasks=1 python -m emsoft_di.master \
  --monte-carlo "$HOME/kikuchipyCUDA/master-source.h5" \
  --output "$HOME/kikuchipyCUDA/master-smoke.h5" \
  --backend cuda --devices 2 --energy-index 0 \
  --npx 16 --dmin 0.05 --direction-batch 4 --max-beams 512
```

This writes a small 33-by-33-per-hemisphere development master. It checks the GPU path, but it is not production resolution and is not yet scientifically validated against an independent EMsoft master.

## 5. Run master generation, dictionary projection, and indexing

Set the actual input paths:

```bash
export KIKUCHIPY_CUDA_ROOT="$HOME/kikuchipyCUDA"
export KIKUCHIPY_CUDA_MC="$KIKUCHIPY_CUDA_ROOT/master-source.h5"
export KIKUCHIPY_CUDA_PATTERNS="$KIKUCHIPY_CUDA_ROOT/patterns.up1"
export KIKUCHIPY_CUDA_ANG="$KIKUCHIPY_CUDA_ROOT/scan.ang"
```

For a small end-to-end smoke run, generate a low-resolution master and index 128 patterns with a coarse 3-degree dictionary:

```bash
export KIKUCHIPY_CUDA_MASTER_NPX=16
sbatch hpc/submit_master_then_index.slurm --limit 128 --resolution 3
```

For a full run, clear the pilot setting. The script defaults to all Monte Carlo energy bins, all UP1 patterns, a 1-degree orientation-sampling request, and two GPUs:

```bash
unset KIKUCHIPY_CUDA_MASTER_NPX
sbatch hpc/submit_master_then_index.slurm --resolution 1
```

`--resolution` is the requested cubochoric orientation-sampling spacing in degrees. For example, `--resolution 1` requests approximately 1-degree sampling, while `--resolution 3` makes a coarser, smaller dictionary. The actual spacing varies with the sampler grid and crystal symmetry; it is not a guarantee of 1-degree indexing accuracy. Smaller values generate a denser, more expensive dictionary.

Neighbour pattern averaging is optional. Add `--npa` to average each preprocessed experimental pattern equally with its available six nearest neighbors on the alternating-hex ANG scan grid:

```bash
sbatch hpc/submit_master_then_index.slurm --resolution 1 --npa
```

NPA may improve pattern signal quality, but increases the effective interaction area and can reduce spatial resolution. Runs without `--npa` index each pattern separately.

The job writes `python-master-JOBID.h5`, indexing results under `dictionary-run-JOBID/`, a log file in the storage directory, and the Monte Carlo penetration heat map described below. The Python/CuPy master implementation does not launch EMsoft or use Fortran. Compare generated masters with an independent EMsoft master and validate orientations before scientific use.

## 6. Export and inspect electron penetration

The full pipeline reads `EMData/MCOpenCL/accum_z` from the OpenCL Monte Carlo HDF5 and exports `monte-carlo-penetration-JOBID.html` under `KIKUCHIPY_CUDA_ROOT`. The interactive heat map sums electron counts over x-y. Its horizontal axis is depth z in nanometers, its vertical axis is incident energy in keV, and the color scale is logarithmic; hovering shows the summed, unscaled count.

To create the heat map from an existing Monte Carlo file without running master generation or indexing:

```bash
python -m emsoft_di.master.volume \
  --monte-carlo "$KIKUCHIPY_CUDA_MC" \
  --output "$KIKUCHIPY_CUDA_ROOT/monte-carlo-penetration.html"
```

The HTML is self-contained. Copy it to your computer and open it in a browser to zoom and inspect electron counts by depth and energy.

## 7. Locate and download results

On Kamiak, list the result files:

```bash
ls -lh "$HOME/kikuchipyCUDA"/python-master-*.h5
ls -lh "$HOME/kikuchipyCUDA"/monte-carlo-penetration-*.html
ls -lh "$HOME/kikuchipyCUDA"/dictionary-run-*/
```

From your computer, copy results back. Set `KAMIAK_USER` to your Kamiak username and `LOCAL_OUTPUT_DIR` to a local destination first:

```bash
scp "$KAMIAK_USER@kamiak.wsu.edu:~/kikuchipyCUDA/monte-carlo-penetration-JOBID.html" \
  "$LOCAL_OUTPUT_DIR/"
scp "$KAMIAK_USER@kamiak.wsu.edu:~/kikuchipyCUDA/dictionary-run-JOBID/indexed.h5" \
  "$LOCAL_OUTPUT_DIR/"
```

Replace `JOBID` with the Slurm job number. Check job status with `squeue -j JOBID`; after it finishes, inspect accounting with `sacct -j JOBID --format=JobID,State,ExitCode,Elapsed` and read the log from the storage directory.