# Blood-Cell-Classification
# 🩸 Blood Cell Classification & Image Preprocessing Web App  

## 🚀 Project Overview
This end-to-end Deep Learning application automates the classification of blood cells into four key categories. By leveraging **Convolutional Neural Networks (CNNs)**, the project aims to assist medical professionals in speeding up hematological analysis and reducing human error in manual counting.

### 🔬 Classification Categories:
* **EOSINOPHIL**
* **LYMPHOCYTE**
* **MONOCYTE**
* **NEUTROPHIL**

---

## 🔬 Dataset  
The dataset used for training is available on Kaggle:  
📌 [Blood Cell Classification Dataset](https://www.kaggle.com/paultimothymooney/blood-cells)  
 
 ---

## 📊 Performance & Results
The model was rigorously trained and validated, achieving state-of-the-art results for this dataset:

| Metric | Value |
| :--- | :--- |
| **Test Accuracy** | **98.5%** |
| **Validation Accuracy** | **95.48%** |
| **F1-Score (Lymphocyte/Monocyte)** | **1.00** |
| **Inference Time (GPU)** | **~10-50 ms** |
| **Inference Time (CPU)** | **~100-200 ms** |

> **Key Milestone:** The model demonstrated significant learning capability, improving from an initial **36% accuracy** at Epoch 1 to over **95%** by Epoch 9.

---

## ✨ Features
* **High-Accuracy Classification:** Uses a custom-tuned Deep CNN optimized for medical imagery.
* **Real-time Image Preprocessing:** Interactive module to apply Rotation, Zooming, Translation, and Flipping.
* **Interactive Web UI:** Built with Streamlit for a seamless user experience (Drag & Drop).
* **Confidence Scoring:** Provides probability scores for each prediction to ensure clinical reliability.
* **Model Comparison:** Evaluated against architectures like ResNet50, VGG16, and EfficientNet.

---

## 💡 Engineering Challenges & Solutions
* **Challenge:** Initial models suffered from overfitting due to the visual similarity of certain cell types.
* **Solution:** Implemented a robust **Data Augmentation** pipeline (Normalization, Flips, Rotations) and added **BatchNormalization** layers to stabilize and accelerate training.
* **Challenge:** Balancing inference speed with accuracy for real-time app usage.
* **Solution:** Optimized the custom CNN architecture to achieve 15.6M parameters, outperforming heavier pre-trained models in both speed and precision for this specific task.

---

## 🛠 Tech Stack
* **Language:** Python 🐍
* **Deep Learning:** TensorFlow / Keras 🤖
* **Computer Vision:** OpenCV 📷
* **Web Framework:** Streamlit 🌐
* **Data Handling:** NumPy, Pandas

---

## 🚀 Installation & Setup

**Clone the Repository**
```bash 
git clone https://github.com/markwael/Blood-Cell-Classification.git
cd Blood-Cell-Classification

