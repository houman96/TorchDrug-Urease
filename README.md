# Generative Modeling of Urease Inhibitor Candidates with TorchDrug's GCPN and RGCN

This project uses the Graph Convolutional Policy Network (GCPN) and Relational Graph Convolutional Network (RGCN) models provided by [TorchDrug](https://torchdrug.ai/) to generate candidate structures informed by reported urease inhibitors.

## Overview

- **Objective**: Generate chemically valid candidate molecules related to reported urease inhibitors.
- **Dataset**: Curated urease inhibitors from [BindingDB](https://www.bindingdb.org/).
- **Models Used**:
  - **GCPN**: Graph Convolutional Policy Network for goal-directed molecular graph generation.
  - **RGCN**: Relational Graph Convolutional Network for capturing relational information in molecular graphs.
- **Training Criteria**:
  - **PPO**: Proximal Policy Optimization for reinforcement learning.
  - **NLL**: Negative Log-Likelihood for supervised learning.
- **Hardware**: Trained on NVIDIA RTX 2060 GPU.
- **Training Details**:
  - **Epochs**: 1000
  - **Batch Size**: 16
  - **Duration**: Approximately 8 hours

## Methodology

### Data Preparation

The training dataset comprised compounds with reported urease activity from BindingDB. The dataset and training scripts are not included in this repository.

### Installation

This project was developed and tested using:

- **TorchDrug version**: 0.2.1  
- **CUDA version**: 11.6.2 
- **Python version**: 3.8.19 
- **Environment manager**: Conda

On Linux x86-64, create the environment from the repository root:

```bash
conda env create -f environment.yml
conda activate torchdrug-urease
python -c 'from importlib.metadata import version; import torch, torch_cluster, torch_scatter; from rdkit import rdBase; print(version("torchdrug"), torch.__version__, torch.version.cuda, torch.cuda.is_available(), rdBase.rdkitVersion)'
```

The check prints the TorchDrug version, PyTorch version, CUDA build, GPU availability, and RDKit version. The CUDA build and GPU availability are separate checks. Use Conda to manage this stack. TorchDrug 0.2.1's PyPI metadata names `rdkit-pypi`, `fair-esm`, and `ninja`, which can produce `pip check` warnings even though the Conda packages provide RDKit, ESM, and the Ninja executable.

### Model Architecture

The neural network architecture consists of 8 layers, each with 256 neurons. The RGCN model serves as the backbone for feature extraction, while the GCPN model facilitates the generation of novel molecular graphs.

### Training Procedure

The training process involves a combination of supervised and reinforcement learning:

- **Supervised Learning**: Utilizing NLL to guide the model in generating valid molecular structures.
- **Reinforcement Learning**: Employing PPO to optimize specific molecular properties, such as drug-likeness and synthetic accessibility.

The training was conducted over 1000 epochs with a batch size of 16, utilizing an NVIDIA RTX 2060 GPU, and completed in approximately 8 hours.

## Results

The trained model generated candidate structures based on a scaffold from our previous paper. The training metrics and molecular property scores do not establish that the generated structures inhibit urease. Experimental activity and selectivity remain to be established for those structures.

## TorchDrug Integration

This project extensively utilizes TorchDrug's capabilities for molecular graph generation and property optimization. For more information on TorchDrug's molecule generation tutorial, visit the [official documentation](https://torchdrug.ai/docs/tutorials/generation.html).

## References

- Kazemzadeh, et al. "Design, Synthesis, and Biological Evaluation of Novel Urease Inhibitors." *ACS Omega*, 2022. [https://pubs.acs.org/doi/full/10.1021/acsomega.2c01028](https://pubs.acs.org/doi/full/10.1021/acsomega.2c01028)
- TorchDrug Molecule Generation Tutorial: [https://torchdrug.ai/docs/tutorials/generation.html](https://torchdrug.ai/docs/tutorials/generation.html)
- BindingDB Information: [https://www.bindingdb.org/bind/info.jsp](https://www.bindingdb.org/bind/info.jsp)

## Recombination

The model archive is split into two parts. Reassemble and test the ZIP archive before extracting it.

### Recombine on Linux:
```bash
cat Urease_GCPN_v5.part01 Urease_GCPN_v5.part02 > Urease_GCPN_v5_full.zip
unzip -t Urease_GCPN_v5_full.zip && unzip Urease_GCPN_v5_full.zip
```

## License

This project is licensed under the Apache License 2.0.
