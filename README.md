# 3D Reconstruction Pipeline

An educational project exploring the fundamentals of 3D reconstruction, photogrammetry, and computer vision techniques including SIFT feature detection and Structure from Motion (SfM).

## Project Overview

This project implements a complete 3D reconstruction pipeline from image datasets to dense 3D meshes. The goal is to understand the underlying principles and algorithms used in modern photogrammetry and 3D reconstruction systems.

## Pipeline Phases

### Phase 0: Dataset Exploration
**Notebook:** `notebooks/00_phase0_dataset_exploration.ipynb`

Initial exploration and preparation of the image dataset. This phase involves:
- Loading and visualizing input images
- Understanding the dataset structure and properties
- Image preprocessing and quality assessment
- Setting up the workspace for reconstruction

### Phase 1: Feature Extraction
**Notebook:** `notebooks/01_phase2_feature_extraction.ipynb`

Extracting distinctive features from images using SIFT (Scale-Invariant Feature Transform):
- SIFT keypoint detection and descriptor computation
- Feature matching between image pairs
- Understanding invariance properties (scale, rotation, illumination)
- Visualizing feature correspondences

### Phase 2: Sparse Reconstruction
**Notebook:** `notebooks/02_phase3_sparse_reconstruction.ipynb`

Building a sparse 3D point cloud using Structure from Motion (SfM):
- Camera pose estimation using matched features
- Bundle adjustment for optimizing camera parameters and 3D points
- Triangulation of matched features into 3D space
- Creating the initial sparse point cloud representation

### Phase 3: Dense Reconstruction
**Notebook:** `notebooks/03_phase4_dense_reconstruction.ipynb`

Densifying the sparse point cloud to create a detailed 3D representation:
- Multi-view stereo (MVS) algorithms
- Dense depth map computation
- Point cloud fusion and filtering
- Generating a dense point cloud with millions of points

### Phase 4: Mesh Reconstruction
**Notebook:** `notebooks/04_phase4.5_mesh_reconstruction.ipynb`

Converting the dense point cloud into a textured 3D mesh:
- Surface reconstruction (Poisson or Delaunay)
- Mesh simplification and cleaning
- Texture mapping from original images
- Exporting final meshes (PLY, OBJ formats)

**Output:** Reconstructed meshes are saved in `results/meshes/`

### Phase 5: Gaussian Splatting (Experimental)
**Notebook:** `notebooks/05_phase6_gaussian_splatting_re.ipynb`

Initial exploration of 3D Gaussian Splatting for novel view synthesis:
- Understanding Gaussian splatting representation
- Setting up the training pipeline
- **Note:** This phase was not continued as it requires extensive training time and GPU resources

## Key Concepts Covered

- **Photogrammetry:** The science of making measurements from photographs
- **SIFT (Scale-Invariant Feature Transform):** Robust feature detection algorithm
- **Structure from Motion (SfM):** Recovering 3D structure from 2D images
- **Bundle Adjustment:** Simultaneous optimization of camera poses and 3D points
- **Multi-View Stereo (MVS):** Dense reconstruction from multiple calibrated images
- **Surface Reconstruction:** Converting point clouds to meshes
- **Gaussian Splatting:** Modern neural rendering technique (experimental)

## Project Structure

```
3d-recon/
├── notebooks/              # Jupyter notebooks for each phase
├── datasets/              # Input image datasets (ignored in git)
├── colmap_workspaces/     # COLMAP working directories (ignored in git)
├── results/               # Reconstruction outputs
│   └── meshes/           # Final mesh outputs (tracked in git)
├── requirements.txt       # Python dependencies
└── README.md             # This file
```

## Technologies Used

- **COLMAP:** Open-source SfM and MVS pipeline
- **OpenCV:** Computer vision library for feature detection
- **Open3D:** 3D data processing library
- **NumPy/SciPy:** Numerical computing
- **Matplotlib:** Visualization
- **Jupyter Notebooks:** Interactive development environment

## Setup

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Install COLMAP for 3D reconstruction (platform-specific)

3. Place your image datasets in the `datasets/` directory

4. Run notebooks sequentially starting from Phase 0

## Results

The final reconstructed 3D meshes can be found in `results/meshes/`. These meshes can be viewed in any standard 3D viewer (MeshLab, Blender, etc.).

## Learning Outcomes

Through this project, I gained hands-on experience with:
- The mathematics behind 3D reconstruction
- Computer vision feature detection and matching algorithms
- Camera calibration and pose estimation
- Multi-view geometry principles
- Point cloud processing and mesh generation
- Understanding trade-offs between speed, accuracy, and completeness in 3D reconstruction

## Future Work

- Complete Gaussian Splatting implementation with proper training infrastructure
- Experiment with different feature detectors (ORB, AKAZE)
- Implement real-time reconstruction pipelines
- Explore neural radiance fields (NeRF)

## Educational Purpose

This project was created for educational purposes to understand the fundamentals of 3D reconstruction and photogrammetry. It demonstrates the complete pipeline from raw images to textured 3D meshes.
