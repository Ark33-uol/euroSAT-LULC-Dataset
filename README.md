# euroSAT-LULC-Dataset

# 🌍 Land Cover Classification using MobileNetV2 (EuroSAT RGB)

## 📌 Overview
This project implements a **MobileNetV2-based CNN** for land cover classification using satellite imagery from the **EuroSAT RGB dataset**.

The model classifies images into 10 terrain categories such as forests, rivers, residential areas, and agricultural land.

---

## 📂 Dataset: EuroSAT RGB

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

### 🔹 Characteristics
- Balanced dataset  
- Suitable for deep learning classification tasks  
- Widely used in remote sensing research  

---

## ⚙️ Installation
- Make sure you have Python 3.8+ installed.
- Typical dependencies:
    - torch
    - torchvision
    - numpy
    - matplotlib
    - seaborn
    - scikit-learn

## 🔮 Future Improvements
- Add data augmentation (rotation, flipping)
- Use pretrained weights more effectively
- Introduce attention-based models
- Evaluate on larger remote sensing datasets

## 📈 Reproducing Results

No manual steps required.
- The pipeline is end-to-end automated
- Dataset handling, training, evaluation, and visualization are all integrated
- 👉 Just run:

## 📜 License
- For academic and research use.