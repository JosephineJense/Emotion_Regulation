# Visualization of Brain Activity in Emotion Regulation
**Author:** Iris Onderwater
**Date:** 10/12/2026
**Link:** https://neurosynth.org/analyses/terms/emotion%20regulation/

## Project description

In this project, brain data related to emotion regulation from Neurosynth is visualized using Python. The uniformity test map is displayed on top of the anatomical brain image to visualize the statistical results. A histogram is created to look at the distribution of positive Z-scores.

## Table of contents

- **anatomical.nii.gz:** The anatomical brain image
- **emotion regulation_uniformity-test_z_FDR_0.01.nii.gz:** The uniformity test map for emotion regulation
- **emotion_regulation.ipynb:** The Python code, explanations and plots
- **README.md:** Explanation and information about the project

## Python packages

- **Nilearn:** Visualization of brain data
- **Nibabel:** Loading MRI images and extracting voxel values
- **Matplotlib:** Plotting the histogram
- **Glob:** Locating the files