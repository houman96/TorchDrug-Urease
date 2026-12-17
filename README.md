# TorchDrug Urease

A molecular generation project based on compounds with reported urease activity. This repository publishes the trained TorchDrug checkpoint, its Conda environment, and a figure from the original run.

## Repository contents

| Files | Purpose |
| --- | --- |
| [`environment.yml`](environment.yml) | Pinned Conda environment |
| [`Urease_GCPN_v5.part01`](Urease_GCPN_v5.part01), [`Urease_GCPN_v5.part02`](Urease_GCPN_v5.part02) | Two parts of the checkpoint ZIP archive |
| [`output.png`](output.png) | Training curves from the reported run |

## Set up the environment

The Conda file targets **Linux x86-64** and pins Python 3.8.19, TorchDrug 0.2.1, PyTorch 1.12.1, CUDA Toolkit 11.6.2, and RDKit 2022.03.5. GPU access requires a compatible NVIDIA driver.

From the repository root, run:

```bash
conda env create -f environment.yml
conda activate torchdrug-urease
```

Check the installation:

```bash
python - <<'PY'
from importlib.metadata import version

import torch
import torch_cluster
import torch_scatter
import torchdrug
from rdkit import rdBase

print("TorchDrug:", version("torchdrug"))
print("PyTorch:", torch.__version__)
print("CUDA build:", torch.version.cuda)
print("CUDA available:", torch.cuda.is_available())
print("RDKit:", rdBase.rdkitVersion)
PY
```

The CUDA build identifies the version PyTorch was built with. `CUDA available` reports whether PyTorch can access a GPU in the current session. TorchDrug's PyPI metadata may cause `pip check` to report `rdkit-pypi`, `fair-esm`, or `ninja` as missing because the Conda environment supplies the corresponding tools under different package names.

## Restore the checkpoint

Get both archive parts from the same commit and run these commands from the repository root. The checksum verifies the assembled ZIP before extraction.

```bash
cat Urease_GCPN_v5.part01 Urease_GCPN_v5.part02 > Urease_GCPN_v5_full.zip
printf '%s\n' 'db68c9b8151d741d2fc7ca77694f9e5c5f24e950f5836ad0a20be81d072fbb6e  Urease_GCPN_v5_full.zip' |
  sha256sum --check &&
  unzip -t Urease_GCPN_v5_full.zip &&
  unzip Urease_GCPN_v5_full.zip
```

The archive contains `Urease_GCPN_v5.pkl`. Only deserialize pickle files from sources you trust.

## Training and results

The original run used a Graph Convolutional Policy Network (GCPN) with an eight-layer Relational Graph Convolutional Network (RGCN) backbone and a hidden dimension of 256. The author curated compounds with reported urease activity from [BindingDB](https://www.bindingdb.org/). Training combined supervised learning with negative log-likelihood and reinforcement learning with proximal policy optimization. The run used an NVIDIA GeForce RTX 2060, a batch size of 16, and 1,000 epochs, taking approximately eight hours. The candidate structures were based on a scaffold from the author's earlier urease study. [Kazemzadeh et al., *ACS Omega* (2022), DOI 10.1021/acsomega.2c01028](https://doi.org/10.1021/acsomega.2c01028)

![Urease model training curves](output.png)

The training curves describe model learning. Urease inhibition and selectivity remain unverified for the generated candidates. The original training dataset and scripts are unavailable in this repository, so the environment and checkpoint alone cannot reproduce the full training run.

## References and license

- [TorchDrug molecule-generation tutorial](https://torchdrug.ai/docs/tutorials/generation.html)
- [Apache License 2.0](LICENSE)
