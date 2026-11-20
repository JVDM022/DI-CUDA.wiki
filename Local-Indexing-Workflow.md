# Local indexing workflow

1. **Import:** enter paths to experimental UP1/UP2, source ANG, and a phase/voltage-matched master H5 or supported SHT. Input paths are on the computer running the server. ANG alone contains no diffraction patterns.
2. **Confirm acquisition order:** `raster` expects a rectangular UP raster, including padding slots for hex scans. `ang-order` requires exactly one UP pattern per ANG row. Coordinate checks cannot prove acquisition order; verify with the acquisition software.
3. **Inspect:** review detector metadata, coordinates, raw patterns and preprocessed patterns. Correct calibration matters to orientation fidelity.
4. **Pilot:** defaults are 128 patterns, 3° sampling, 2× binning and Gaussian background sigma 3 in binned pixels. Binning must divide detector dimensions. Sigma 0 disables background subtraction. Sampling spacing is not a guarantee of orientation accuracy.
5. **Start:** the app builds a disk-backed dictionary, then matches experimental batches using NCC. It reports progress, saves completed batches, and supports pausing after the current batch.
6. **Review:** inspect NCC, best–second score gap, mapped validity and experimental/best-match pattern previews.
7. **Full scan:** use limit 0 and a new output folder. Finer sampling increases time and dictionary storage requirements substantially.

## Resume

Use identical input files, settings and the same run folder. SHA256 hashes reject changed inputs. Device may change between resumes; other setting changes require a new folder. Hashing reads complete files and may take time.

If the process crashed, confirm it has stopped before manually deleting a stale `.workflow.lock`. Retain `state.json`, `dictionary.npy` and `checkpoint.h5`. Do not edit intermediate data. Resume handles process interruption; it is not protection against disk corruption.

## Ni demo

After installing the optional SHT decoder, run:

```bash
python app/create_demo.py /tmp/my-ni-demo
```

Use `scan.up1`, `scan.ang` and `Ni-demo-master.h5` from that folder. Set sampling 30°, binning 1, sigma 0, limit 0, and choose a new result subfolder. On Windows choose a suitable new local destination instead of `/tmp/my-ni-demo`.

The demo contains four synthetic patterns from the bundled Ni 20 kV SHT master and saved ground-truth quaternions. It is a pipeline consistency example, not acquired experimental data.
