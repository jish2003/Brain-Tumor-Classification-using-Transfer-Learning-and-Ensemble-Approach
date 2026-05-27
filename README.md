# 🧠 Brain Tumor Classification using Transfer Learning & Ensemble Approach

[![Published](https://img.shields.io/badge/Published-IRO%20JSCP%20Journal-blue)](https://irojournals.com/jscp/article/view/1601/1443)
[![Python](https://img.shields.io/badge/Python-3.10-green)](https://www.python.org/)
[![TensorFlow](https://img.shields.io/badge/TensorFlow-2.15-orange)](https://www.tensorflow.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> 📄 **Published Research Paper:** [Brain Tumor Classification using Transfer Learning and Ensemble Methods — IRO Journal of Dependable and Secure Computing (JSCP)](https://irojournals.com/jscp/article/view/1601/1443)

---

## 📌 Overview

Brain tumors are among the most life-threatening medical conditions, and early accurate diagnosis is critical for treatment outcomes. This project presents a deep learning pipeline for **automated multi-class brain tumor classification from MRI scans** using **Xception-based Transfer Learning** with **Keras Tuner Hyperparameter Optimization**.

The model classifies brain MRI images into **4 categories**:
| Class | Description |
|---|---|
| 🔴 Glioma | Tumor arising from glial cells |
| 🟠 Meningioma | Tumor from the meninges |
| 🟡 Pituitary | Tumor in the pituitary gland |
| 🟢 No Tumor | Healthy brain scan |

---

## 📊 Results

### Model Performance

| Metric | Train | Validation | Test |
|---|---|---|---|
| **Accuracy** | 97.13% | 94.81% | 92.68% |
| **Precision** | 97.16% | 94.95% | 92.68% |
| **Recall** | 97.13% | 94.81% | 92.68% |
| **Loss** | 0.1124 | 0.3053 | 0.4035 |

### Training Progress (10 Epochs)

| Epoch | Train Acc | Val Acc | Val Loss |
|---|---|---|---|
| 1 | 85.07% | 92.98% | 0.2118 |
| 3 | 99.18% | 98.32% | 0.0500 |
| 6 | 99.46% | 99.24% | 0.0197 |
| 9 | 99.75% | **99.54%** | 0.0204 |
| 10 | 99.54% | 95.11% | 0.2882 |

> 📈 **Best validation accuracy: 99.54% at Epoch 9**

---

## 🗂️ Repository Structure
