# AI4Space – Assignment2

## CNN-Based Land Cover Classification Using Satellite Imagery (EuroSAT / Sentinel-2) 

Group 11

------------------------------------------------------------------------

## Project Overview

This project applies Convolutional Neural Network (CNN) models to land cover classification using multi-spectral satellite imagery from the EuroSAT dataset (based on Sentinel-2). Multiple architectures are implemented and compared, including a custom CNN baseline and transfer-learning variants (ResNet-18, EfficientNet-B0).

------------------------------------------------------------------------

## Dataset: EuroSAT RGB

The **EuroSAT RGB dataset** is a benchmark dataset for remote sensing image classification.

### 🔹 Key Details
- **Total Images:** 10,000  
- **Classes:** 10  
- **Images per Class:** 1,000  
- **Image Type:** RGB satellite images (Sentinel-2)

### 🔹 Classes
- Annual Crop  
- Forest  
- Herbaceous Vegetation  
- Highway  
- Industrial  
- Pasture  
- Permanent Crop  
- Residential  
- River  
- Sea or Lake  

------------------------------------------------------------------------

## Requirements

### Python Version

-   Python 3.8 or higher

### Dependencies

- Make sure you have Python 3.8+ installed.
- Typical dependencies:
    - torch
    - torchvision
    - numpy
    - matplotlib
    - seaborn
    - scikit-learn

------------------------------------------------------------------------

## Dataset Setup

The project uses the **EuroSAT RGB dataset** (Sentinel-2 satellite imagery, 10 land cover classes, 27,000 images at 64×64 pixels).

### Option 1 – Download via Script (Recommended)

The notebook will automatically download and extract EuroSAT when run for the first time using `torchvision.datasets.EuroSAT`.

### Option 2 – Manual Download

1.  Visit: <https://github.com/phelber/EuroSAT>
2.  Download `EuroSATallBands.zip` or the RGB version `EuroSAT.zip`
3.  Extract to `data/EuroSAT/`

------------------------------------------------------------------------

## How to Run

### Option 1 – Google Colab (Recommended)

1.  Upload `AI4Space_CW2.ipynb` to [Google Colab](https://colab.research.google.com/)
2.  Set runtime to **GPU**: `Runtime → Change runtime type → T4 GPU`
3.  Run all cells: `Runtime → Run all`

### Option 2 – Local Jupyter Notebook

1.  Clone or download this repository

2.  Install dependencies (see Requirements above)

3.  Launch Jupyter:

    ``` bash
    jupyter notebook AI4Space_CW2.ipynb
    ```

4.  Run all cells in order from top to bottom

### Option 3 – Command Line (Convert & Run)

``` bash
jupyter nbconvert --to script AI4Space_CW2.ipynb
python AI4Space_CW2.py
```

------------------------------------------------------------------------

## Notebook Structure

The notebook is organized into the following sections:

| Section | Description |
|------------------------------|------------------------------------------|
| 1\. Setup & Imports | Library imports and environment checks |
| 2\. Dataset Loading & Preprocessing | EuroSAT download, normalization, train/val/test split |
| 3\. Data Augmentation | Random flips, rotations, colour jitter |
| 4\. Custom CNN Model | Architecture definition and parameter summary |
| 5\. Transfer Learning Models | ResNet-18 and EfficientNet-B0 fine-tuning |
| 6\. Training Loop | Cross-entropy loss, Adam optimizer, LR scheduler |
| 7\. Evaluation | Accuracy, precision, recall, F1, confusion matrix |
| 8\. Results & Visualizations | Accuracy/loss curves, sample predictions |
| 9\. Comparison Table | Side-by-side model performance summary |

------------------------------------------------------------------------

## Reproducing Results

To reproduce the reported results exactly:

1.  Set the random seed (already set in the notebook):

    ``` python
    torch.manual_seed(42)
    np.random.seed(42)
    ```

2.  Use the same train/val/test split (80/10/10)

3.  Run for the specified number of epochs (default: 30)

4.  Results will be saved to the `results/` folder automatically

Expected results (approximate):

| Model                  | Test Accuracy |
|------------------------|---------------|
| Custom CNN             | \~82%         |
| ResNet-18 (fine-tuned) | \~93%         |
| EfficientNet-B0        | \~95%         |

------------------------------------------------------------------------

## Hardware

-   Developed and tested on: Google Colab (NVIDIA T4 GPU, 15GB VRAM)
-   Estimated training time: \~15 min (Custom CNN) / \~25 min (ResNet-18) on T4 GPU
-   CPU-only training is supported but significantly slower (\~3–5× longer)

------------------------------------------------------------------------

## AI Usage Declaration

Generative AI tools (Claude, ChatGPT) were used to assist with: - Code debugging and refactoring - Grammar checking in the report

All AI-generated content was critically reviewed and manually verified by the team. Outputs were not used verbatim. See the AI declaration section of the report for full details.

------------------------------------------------------------------------

## Authors

Group 11 – AI4Space, Assignment 2\
Module: AI for Space Applications\
Submission Deadline: 27/04/2026

------------------------------------------------------------------------

## References

-   Helber, P., et al. (2019). EuroSAT: A Novel Dataset and Deep Learning Benchmark for Land Use and Land Cover Classification. *IEEE Journal of Selected Topics in Applied Earth Observations and Remote Sensing.*
-   He, K., et al. (2016). Deep Residual Learning for Image Recognition. *CVPR.*
-   Tan, M. & Le, Q. (2019). EfficientNet: Rethinking Model Scaling for CNNs. *ICML.*
