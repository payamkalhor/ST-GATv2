# ST-GATv2

Single-task GATv2 graph neural network models for solubility, lipophilicity, melting point and
hydration free energy prediction.

Code accompanying the preprint **Multitask Neural Networks for Multi-Solvent Solubility Prediction:
Joint Learning with Lipophilicity, Melting Point, and Hydration Free Energy** (P. Kalhor, 2026).
Preprint: https://doi.org/10.26434/chemrxiv.15012822/v1

## Overview

The experiments train a graph attention network (GATv2 layers from KGCNN, with edge features) on a
visual graph dataset (VGD) and evaluate it on a held-out test set. They are used as a graph
neural network baseline in the study.The hyperparameters (number of message passing layers and units, attention heads, final MLP size,
dropout rate, learning rate, batch size and epochs) were tuned manually from run to run and are set
at the top of the script. The values in the script are the defaults of the last run, not necessarily
those of every reported result. Each experiment is repeated for independent random train-test splits (80% train, 20% test). 

| File | Description |
|---|---|
| `vgd_multitask_gnn__gatv2_multi.py` | GATv2 experiment (model definition and settings). Extends the base experiment. |
| `vgd_multitask_gnn.py` | Base experiment: loads the dataset, trains and evaluates the model, and writes result plots and a LaTeX table. |

## Requirements

Python with `graph_attention_student`, `kgcnn`, `pycomex`, `visual_graph_datasets`, TensorFlow/Keras,
scikit-learn, Matplotlib and NumPy. The scripts use the functional experiment API of `pycomex` (`pycomex.functional.experiment`), so a
`pycomex` release that provides it is required. `kgcnn` and `graph_attention_student` must be
versions compatible with it and with the installed TensorFlow.
The exact package versions of the environment used for the experiments were not recorded. The
upstream megan_multitask project requires `pycomex >= 0.9.2`, `graph-attention-student >= 0.11.0`
and `visual-graph-datasets >= 0.11.0`.

## Input data

The scripts read a visual graph dataset (VGD): a folder of molecular graphs with their target values.
See https://github.com/aimat-lab/megan_multitask and the `visual_graph_datasets` package for how to
create one from a CSV file. For single-task runs, the dataset contains a single target. The dataset
files are not stored here. The data (16 of the 19 tasks; the three Reaxys-derived datasets cannot be redistributed) are
available on Zenodo: https://doi.org/10.5281/zenodo.24731798. A visual graph dataset can be created
from them as described above.

## Running the code

Set the path of the dataset and run the GATv2 experiment:

```
export VGD_PATH=/path/to/visual_graph_dataset
python vgd_multitask_gnn__gatv2_multi.py
```

The number of targets is set by `NUM_TARGETS` at the top of the script. `NUM_TARGETS = 1` runs a
single-task experiment, with the name of the target in `TARGET_NAMES`.

Results (metrics such as MSE and R², regression plots and a LaTeX table) are written to a results
folder next to the script, created by `pycomex`.

## Related repositories

This repository is part of a set of repositories accompanying the preprint
(https://doi.org/10.26434/chemrxiv.15012822/v1):

* [MT-DNN](https://github.com/payamkalhor/MT-DNN): multitask DNN with multi-objective Bayesian
  optimisation for the 19 tasks.
* [MT-ST-MEGAN](https://github.com/payamkalhor/MT-ST-MEGAN): multitask and single-task MEGAN model.
* [ST-GATv2](https://github.com/payamkalhor/ST-GATv2): single-task GATv2 models.
* [ST-Models](https://github.com/payamkalhor/ST-Models): single-task RF, GPR, SVR and DNN
  (hyperparameters taken from selected MT-DNN) baselines.
* [ST-DNN-Full](https://github.com/payamkalhor/ST-DNN-Full): single-task DNN model with the
  hyperparameters optimized fully with multi-objective Bayesian optimisation.

## Attribution

The code in this repository was written by Jonas Teufel (Karlsruhe Institute of Technology) and is
included with his permission. It uses his `graph_attention_student` package. The only change made by
P. Kalhor is that the dataset path is read from the environment variable `VGD_PATH` and the target
selection was set for the experiments of the study.

If you use this code, please also cite the MEGAN paper, which is the basis of this work:
J. Teufel, L. Torresi, P. Reiser, P. Friederich, *MEGAN: Multi-Explanation Graph Attention Network*,
arXiv:2211.13236.

## Citation

If you use this repository, please cite the associated preprint:

```bibtex
@misc{kalhor2026multitask,
  author    = {Kalhor, Payam},
  title     = {Multitask Neural Networks for Multi-Solvent Solubility Prediction: Joint Learning with Lipophilicity, Melting Point, and Hydration Free Energy},
  year      = {2026},
  publisher = {ChemRxiv},
  doi       = {10.26434/chemrxiv.15012822/v1},
  url       = {https://doi.org/10.26434/chemrxiv.15012822/v1},
  note      = {Preprint}
}
```

## License

MIT License, Copyright (c) 2023 Jonas Teufel (see `LICENSE`). The licence applies to the code only;
the data remain subject to the licences of their original sources, which are listed in the preprint.
