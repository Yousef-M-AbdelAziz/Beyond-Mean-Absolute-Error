# Beyond Mean Absolute Error: On the Reliability of Machine-Learning Predictions of Polarized Dielectric Properties

This repository contains the code, data, and trained models for benchmarking machine-learning predictions of polarized (tensor) dielectric properties, using JARVIS-DFT data with two functionals:

- **OptB88vdW** targets: `epsx`, `epsy`, `epsz`, `eps_avg`
- **mBJ** targets: `mepsx`, `mepsy`, `mepsz`, `meps_avg`

Five materials are held out of training and used as test cases: CsPbI2Br, FeS2, TiO2, ZnO, and ZrO2.

## Repository structure

| Folder | Contents |
|---|---|
| `Regression/` | Classical regression pipelines (RF, GBR, AdaBoost, DTR, SVM, XGBoost, LightGBM, CatBoost) on Matminer features, with `OPT/` and `MBJ/` variants. |
| `Modnet/` | MODNet multi-target models (training and prediction notebooks) for `OPT/` and `MBJ/`. |
| `AnisoNet/` | AnisoNet (E(3)-equivariant) training data preparation, checkpoints, and inference for `OPT/` and `MBJ/`. |
| `OptiMate/` | OptiMate GAT model: graph construction from CIFs, training, and prediction of dielectric spectra. |
| `DATA/` | JARVIS-DFT 3D dump and the Matminer feature table. |
| `cifs/` | CIF files of the five test materials. |

Each model folder has its own `requirements.txt`. Use a separate virtual environment per model, since the dependencies differ.

## Getting started

```bash
git lfs install
git clone [https://github.com/Yousef-M-AbdelAziz/Beyond-Mean-Absolute-Error.git](https://github.com/Yousef-M-AbdelAziz/Beyond-Mean-Absolute-Error.git)
cd Beyond-Mean-Absolute-Error
git lfs pull
```

Then create an environment and install the requirements for the model you want to run:

```bash
python -m venv venv
venv\Scripts\activate        # Windows
# source venv/bin/activate   # Linux/macOS
pip install -r AnisoNet/requirements.txt   # or Modnet/ or OptiMate/
```

## Git LFS

Large files (datasets, checkpoints, model weights, pickles, spreadsheets, JSON feature files) are stored with [Git LFS](https://git-lfs.com). Install Git LFS before cloning, or run `git lfs pull` afterwards, otherwise these files will appear as small pointer files.

## Notebook notes

- Notebooks use Windows-style relative paths (e.g. `DATA\jarvis_matminer_features.csv`) and `os.chdir(...)` calls pointing to a local directory. Adjust these to your machine.
- AnisoNet training notebook prepares the dataset for the corresponding upstream repository. To train from scratch, install the model from its original repository and follow its instructions, using the dataset generated here.
- The Regression, MODNet, and OptiMate notebooks train and tune their models inside the notebook.

