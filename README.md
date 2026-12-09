# Simpsons Character Classification with a Multi-Class Perceptron

A from-scratch multi-class perceptron that classifies images of 10 Simpsons characters, comparing grayscale and RGB inputs, normalisation methods, learning rates, stopping criteria and data augmentation.

The binary perceptron is extended to multi-class classification using a one-vs-rest setup: ten `BinaryPerceptron` objects are combined in a `MultiClassPerceptron`, which predicts the class with the highest score.

## Key Results
| Model | Validation Accuracy | Test Accuracy | Macro F1 |
|---|---|---|---|
| Grayscale (Z-score, LR = 0.1) | 23.25% | 21.05% | 0.2084 |
| RGB (0–1, LR = 1.5) | 41.44% | 40.20% | 0.3866 |

- Colour information nearly doubled test accuracy, with the largest recall gains for Ned, Marge and Milhouse.
- Brightness augmentation gave the best mean test accuracy across five seeds (37.70% vs 35.72% with no augmentation) and the lowest variance.

![Validation accuracy by learning rate and normalisation](output.png)

## What the Notebook Covers
- Loads and processes grayscale and RGB images
- Implements binary and multi-class perceptrons using object-oriented design
- Compares update-threshold and fixed-epoch stopping criteria
- Tunes learning rate across no normalisation, 0–1 scaling and Z-score normalisation
- Evaluates accuracy, precision, recall, F1 score and confusion matrices
- Compares grayscale and RGB performance per character
- Evaluates brightness and rotation augmentation across five random training seeds

## Requirements
- Python 3
- Jupyter Notebook
- NumPy, Pillow, Matplotlib, scikit-learn

```bash
pip install -r requirements.txt
```

## Dataset Setup
The Simpsons-MNIST dataset is not included in this repository. Place the dataset folder (`A2-dataset`) in the same directory as the notebook before running it.

## Running the Notebook
1. Open `perceptron_classification.ipynb` in Jupyter Notebook.
2. Restart the kernel and run all cells from top to bottom.

## Reproducibility
- Fixed random seeds are used for train/validation splitting, augmentation and training experiments.
- Five different training-order seeds are used for the augmentation comparison.

## Files
- `perceptron_classification.ipynb`: implementation, experiments and evaluation
- `output.png`: hyperparameter tuning visualisation
- `requirements.txt`: Python dependencies

## Author
Gianni Roman
