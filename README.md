Here is a clean, professional, GitHub-ready **README.md** for your project.
It highlights your workflow, results, novelty, code structure, and reproduction steps.

---

# 🐄 **Muzzle-Based Cattle Identification Using Classical Machine Learning**

A complete end-to-end system for biometric cattle identification using muzzle images, handcrafted texture features, and classical machine learning techniques. Achieves **98.68% accuracy** on a 4,923-image dataset using HOG + Logistic Regression.

---

## 📌 **Overview**

This project implements a **lightweight, explainable, classical ML pipeline** for cattle identification using muzzle print images. Unlike deep learning–based approaches, this system runs efficiently on CPU and is suitable for farms, mobile devices, and low-resource environments.

The project includes:

* Image preprocessing
* Handcrafted feature extraction (HOG, LBP, GLCM)
* ML model benchmarking (SVM, KNN, RF, Logistic Regression)
* Feature fusion experiments
* Robustness testing (blur, lighting, noise, motion)
* 5-fold & 10-fold cross-validation
* Complete reproducible codebase with notebooks

---

## 🚀 **Key Results**

| Feature Method       | Best Model          | Accuracy   |
| -------------------- | ------------------- | ---------- |
| **HOG**              | Logistic Regression | **98.68%** |
| LBP                  | Random Forest       | 58.48%     |
| GLCM                 | Random Forest       | 57.36%     |
| **HOG + LBP**        | Logistic Regression | 98.78%     |
| **HOG + GLCM**       | Logistic Regression | 98.48%     |
| **HOG + LBP + GLCM** | Logistic Regression | 98.68%     |

### ✔ Robustness (HOG + LR)

| Distortion             | Accuracy      |
| ---------------------- | ------------- |
| Gaussian blur          | **0.9980**    |
| Lighting (bright/dark) | 0.9858–0.9990 |
| Motion blur            | 0.7584        |
| Gaussian noise         | **0.0193**    |

### ✔ Cross-validation

* **5-fold accuracy:** 0.9833 ± 0.0039
* **10-fold accuracy:** 0.9849 ± 0.0049

➡️ **Stable, high-performing, and reliable across dataset splits.**

---

## 🧠 **Why Classical ML?**

* Runs on CPU (no GPU needed)
* Lightweight and deployable in the field
* Explainable and interpretable
* Feature extractors (HOG, LBP, GLCM) directly encode biometric cues
* Ideal for datasets where deep learning is unnecessary or expensive

---

## 🧬 **Technical Pipeline**

### **1. Preprocessing**

* Load and resize images
* Convert to grayscale
* Save processed images

### **2. Feature Extraction**

Implemented:

* **HOG** (ridge orientation patterns)
* **LBP** (micro texture)
* **GLCM** (co-occurrence statistics)

### **3. Model Training**

Benchmarked:

* Logistic Regression
* SVM (RBF)
* k-Nearest Neighbors
* Random Forest

### **4. Feature Fusion**

* HOG + LBP
* HOG + GLCM
* HOG + LBP + GLCM

### **5. Validation**

* Train/test split (80/20)
* 5-fold and 10-fold cross-validation
* Robustness tests under:

  * Gaussian blur
  * Motion blur
  * Bright/dark illumination
  * Gaussian noise
  * High contrast

---

## 📂 **Project Structure**

```
project/
│
├── data/
│   ├── raw/                         # Original dataset
│   ├── processed/                   # Preprocessed images
│   └── labels.csv                   # Image paths + labels
│
├── models/
│   ├── saved/                       # Trained model files
│   ├── hog_features.pkl
│   ├── lbp_features.pkl
│   └── glcm_features.pkl
│
├── notebooks/
│   ├── 01_Dataset_Inspection.ipynb
│   ├── 02_Preprocessing.ipynb
│   ├── 03_Feature_LBP.ipynb
│   ├── 04_Feature_GLCM.ipynb
│   ├── 05_Feature_HOG.ipynb
│   ├── 06_Robustness_Testing.ipynb
│   ├── 07_KFold_CrossValidation.ipynb
│   ├── 08_Feature_Fusion_HOG_LBP.ipynb
│   └── 09_Feature_Fusion_HOG_GLCM.ipynb
│
└── README.md
```

---

## 🔧 **Installation**

```bash
pip install -r requirements.txt
```

Requirements include:

* numpy
* pandas
* scikit-learn
* scikit-image
* opencv-python
* matplotlib

---

## ▶️ **How to Run the Project**

### **Step 1: Place dataset inside:**

```
data/raw/BeefCattle_Muzzle_Individualized/
```

### **Step 2: Run preprocessing notebook**

Creates processed images + labels.

### **Step 3: Run feature extraction notebooks**

Generates HOG/LBP/GLCM feature files.

### **Step 4: Train ML models**

Use HOG features for optimal performance.

### **Step 5: Evaluate**

* Compare ML models
* See robustness performance
* Validate with K-fold

---

## 🧪 **Reproducible Final Model**

**Final Model:** Logistic Regression on HOG
**Accuracy:** 98.68%
**Saved at:**

```
models/saved/LogisticRegression_HOG.pkl
```

---

## 📝 **Novelty & Contributions**

* First comprehensive classical ML benchmarking for muzzle identification
* Full comparison of three major texture descriptors
* Multi-class ML classification over 4923 images
* Robustness testing under real-farm distortions
* Feature fusion experiments to test complementary cues
* Statistical validation via 5-fold & 10-fold cross-validation
* Lightweight, real-time deployable model

---

## 🙌 **Acknowledgments**

Dataset: Beef Cattle Muzzle Individualized Image Dataset
Tools: Python, OpenCV, scikit-learn, scikit-image