# Installation

Use Python 3.11. Install from the v0.1.0 release source archive, or clone the release tag:

```bash
git clone --branch v0.1.0 https://github.com/JVDM022/DI-CUDA.git
cd DI-CUDA
```

This repository is private; authenticate with an account that has access. Source archives do not include Git history.

## macOS / Linux

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[app]'
python -m streamlit run app/indexing_app.py --server.address 127.0.0.1
```

On macOS, after installation you can also double-click `Start Indexing Studio.command`.

## Windows (PowerShell)

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e ".[app]"
.\.venv\Scripts\python.exe -m streamlit run app/indexing_app.py --server.address 127.0.0.1
```

Open the local URL printed by the server. This release distributes source; no new Windows executable is included. Windows execution was not validated by the development-machine checks.

## Optional NVIDIA acceleration

With the app environment active, install the extra matching your CUDA setup:

```bash
python -m pip install -e '.[cuda12]'
```

The app automatically selects CPU when CUDA is unavailable. Runtime CUDA errors stop the run and preserve completed checkpoints; they do not automatically rerun the failing batch on CPU.

## Optional SHT decoder

On macOS/Linux with a C++ compiler and the environment active:

```bash
c++ -std=c++14 -O2 tools/sht/read_sht.cpp -o "$VIRTUAL_ENV/bin/emsoft-di-read-sht"
```

The existing reader reconstructs SHT coefficients into Lambert maps in memory. It does not write a standalone converted EMsoft H5. On Windows, supply a compatible decoder on PATH or use a supported master H5.
