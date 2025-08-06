# Dark Sector Classifier

A machine learning framework for classifying jets from dark sector models vs Standard Model backgrounds in particle physics.

## Features

- Data loading and preprocessing for HDF5 particle physics datasets
- Implementation of dense and DeepSets neural network architectures
- Comprehensive training and evaluation pipeline
- Leave-one-out experiments for model robustness testing
- Cross-model performance evaluation
- Publication-quality visualization tools

## Installation

```bash
# Clone the repository
git clone https://github.com/username/dark-sector-classifier.git
cd dark-sector-classifier

# Install dependencies
pip install -r requirements.txt

# Install the package in development mode
pip install -e .
```

## Repository Structure

- `config/`: Configuration files for experiments
- `data/`: Data storage (raw, processed, results)
- `notebooks/`: Jupyter notebooks for analysis
- `scripts/`: Command-line scripts
- `src/`: Source code modules
  - `data/`: Data loading and processing
  - `models/`: Model architectures and training
  - `evaluation/`: Metrics and evaluation
  - `visualization/`: Plotting and visualization
  - `utils/`: Utility functions
