# TSFSP-OR reproducibility package

This repository accompanies *Logic-based Benders decomposition for the two-stage flow shop scheduling problem with operation rejection*.

[Download the complete v0.11 package](https://github.com/gjxu0928/TSFSP-OR/releases/download/v0.11/TSFSP_public_release.zip) · [Release notes and checksum](https://github.com/gjxu0928/TSFSP-OR/releases/tag/v0.11)

The ZIP contains all 800 benchmark instances and the Table 1 example, the proposed algorithms and comparison methods, and commands for reproducing the paper experiments. Extract the ZIP and follow its `README.md`.

```sh
python -m pip install -r requirements.txt
python run.py
```

The default LBBD-JR run returns the certified objective 17869. The exact methods require a working Gurobi license. In the ZIP, the Benders loop is in `algorithms/lbbd.py`, the master problem is in `models/benders_master.py`, and the explanatory note is in `reproducibility/docs/ALGORITHM_SOURCE.md`.
