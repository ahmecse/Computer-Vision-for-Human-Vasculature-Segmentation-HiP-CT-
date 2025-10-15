# Human Vasculature Segmentation (HiP-CT)

## Project Information

This project addresses the Kaggle competition **SenNet + HOA - Hacking the Human Vasculature in 3D** (January 2024).

## Project Description

The competition goal is to segment blood vessels by training models on 3D **Hierarchical Phase-Contrast Tomography (HiP-CT)** data from human kidneys, enabling a comprehensive mapping of vasculature across the human body. The output improves understanding of blood vessel size, shape, branching angles, and patterning in human tissue.

This project focuses on a subset:

* Uses **2D slices** from 3D HiP-CT scans.
* Trains a **YOLOv8 segmentation model** on a selected portion of the dataset.

**YOLOv8**: Latest version of Ultralytics YOLO; optimized for detection, segmentation, pose estimation, tracking, and classification. It improves performance, flexibility, and efficiency over prior versions.

## Dataset

The full dataset is available on [Kaggle](https://kaggle.com/competitions/blood-vessel-segmentation).
This repository contains a subset of images and corresponding masks converted to **YOLOv8-compatible text format**.

**Reference**:
Yashvardhan Jain, Katy Borner, Claire Walsh, Nancy Ruschman, Peter D. Lee, Griffin M. Weber, Ryan Holbrook, Addison Howard. (2023). *SenNet + HOA - Hacking the Human Vasculature in 3D*. Kaggle.
