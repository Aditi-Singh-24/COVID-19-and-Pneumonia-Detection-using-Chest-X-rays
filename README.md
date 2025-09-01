# LungVision: Covid-19 & Pneumonia Detector

A deep learning project that applies **Convolutional Neural Networks (CNNs)** to classify chest X-ray images into **COVID-19**, **Pneumonia**, and **Normal** categories. The pipeline integrates **contrast enhancement, salt-and-pepper noise removal, and wavelet transforms** to improve diagnostic features and model performance.  

---

## 🔬 Project Overview
- Developed a CNN-based classifier in **TensorFlow/Keras**.  
- Preprocessing pipeline:  
  - **Histogram Equalization** for contrast enhancement  
  - **Median Filtering** for salt-and-pepper noise removal  
  - **Wavelet Transform** for hierarchical feature extraction  
- Applied **data augmentation & normalization** using `ImageDataGenerator`.  
- Achieved **89% test accuracy** after training on chest X-ray datasets.  

---

## 📂 Dataset
Dataset includes chest X-ray images across three classes:  
- **COVID19**  
- **PNEUMONIA**  
- **NORMAL**  

---

## 🧠 Model Architecture
- **Convolutional Layers (3)** → Feature extraction  
- **Batch Normalization & MaxPooling** → Stable training & dimensionality reduction  
- **Dropout** → Regularization to prevent overfitting  
- **Fully Connected Layers** with Softmax → 3-class classification  

**Optimizer:** Adam (lr = 0.0001)  
**Loss:** Categorical Crossentropy  
**Batch Size:** 32  
**Epochs:** 5  

---

## 📊 Results
- **Test Accuracy:** ~89%  
- Successfully classified unseen chest X-ray images into COVID-19, Pneumonia, or Normal.  
