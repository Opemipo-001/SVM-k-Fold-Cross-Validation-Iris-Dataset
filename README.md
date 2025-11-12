# Classical SVM Baselines with k-Fold Cross-Validation on Iris Dataset

## Overview
This notebook implements **k-Fold Cross-Validation** using **Support Vector Machines (SVMs)** on the **Iris dataset**.  
It evaluates the performance of different kernels (linear and polynomial) and outputs fold-wise and mean accuracy.  
The notebook serves as a **classical ML benchmark**, useful for comparison with Quantum Machine Learning approaches.

## Objectives
- Load and explore the Iris dataset using `scikit-learn`.  
- Split data into training and testing sets.  
- Train SVM classifiers with **linear** and **polynomial** kernels.  
- Apply **k-Fold Cross-Validation** (5 folds) to measure model performance.  
- Print accuracy scores for each fold and calculate the mean accuracy.

## Tools & Libraries
- Python 3.x
- NumPy
- scikit-learn (SVM, datasets, model_selection)
