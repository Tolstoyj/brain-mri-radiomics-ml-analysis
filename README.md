# Brain MRI Radiomics-Style Numerical Dataset - ML Analysis

A comprehensive machine learning analysis of radiomics-style numerical features extracted from brain MRI images. This project includes exploratory data analysis, baseline model training, and feature selection techniques.

## 📊 Dataset Credits

**Dataset Owner:** [AADI GUPTA](https://www.kaggle.com/aadigupta1601)  
**Dataset Source:** [Brain MRI Radiomics-Style Numerical Dataset](https://www.kaggle.com/datasets/aadigupta1601/brain-mri-radiomics-style-numerical-dataset)  
**Original Dataset:** Derived from [Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/miadul/brain-tumor-mri-dataset) by [Arif Miah](https://www.kaggle.com/miadul)

## 📁 Project Structure

```
.
├── dataset/
│   ├── brain_mri_rich_features.csv      # Main dataset with radiomics features
│   ├── feature_description.csv          # Feature descriptions
│   └── README.txt                       # Dataset info
├── notebooks/
│   ├── EDA_Brain_MRI_Radiomics.ipynb                           # Exploratory Data Analysis
│   ├── 02_Baseline_Models.ipynb                                # Baseline ML models
│   └── 03_Feature_Selection_Dimensionality.ipynb              # Feature selection & PCA
└── README.md                           # This file
```

## 🎯 Notebooks Overview

### 1. EDA_Brain_MRI_Radiomics.ipynb
**Exploratory Data Analysis**
- Dataset loading (local and Kaggle compatible)
- Data quality checks (missing values, duplicates)
- Class distribution analysis
- Feature distribution visualizations
- Correlation analysis

### 2. 02_Baseline_Models.ipynb
**Baseline Machine Learning Models**
- Data preparation and train/test split
- Model training: Logistic Regression, SVM (RBF), Random Forest
- Model comparison and evaluation
- Confusion matrix and classification reports
- Feature importance analysis (Random Forest)

### 3. 03_Feature_Selection_Dimensionality.ipynb
**Feature Selection & Dimensionality Reduction**
- Variance threshold filtering
- Correlation-based feature pruning
- Univariate feature selection (ANOVA F-test)
- PCA for dimensionality reduction and visualization
- Model performance comparison with reduced features

## 📈 Key Results

- **Dataset Size:** 7,023 samples with 26 radiomics features
- **Classes:** 4 classes (glioma, healthy, meningioma, pituitary)
- **Baseline Model:** Random Forest with ~0.93 accuracy
- **Features:** Includes intensity statistics, GLCM texture, FFT frequency, edge-based, and LBP features

## 🛠️ Requirements

```bash
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
```

## 🚀 Usage

1. **Clone the repository:**
   ```bash
   git clone <repository-url>
   cd "Brain MRI Radiomics-Style Numerical Dataset"
   ```

2. **Download the dataset:**
   - Option 1: Download from [Kaggle](https://www.kaggle.com/datasets/aadigupta1601/brain-mri-radiomics-style-numerical-dataset) and place in `dataset/` folder
   - Option 2: Use the dataset directly in Kaggle Notebooks (path will auto-detect)

3. **Run notebooks:**
   ```bash
   jupyter notebook notebooks/
   ```

## 📝 License

This project is for educational and research purposes. Please refer to the original dataset licenses:
- [Brain MRI Radiomics-Style Numerical Dataset](https://www.kaggle.com/datasets/aadigupta1601/brain-mri-radiomics-style-numerical-dataset)
- [Brain Tumor MRI Dataset](https://www.kaggle.com/datasets/miadul/brain-tumor-mri-dataset)

## 🙏 Acknowledgments

- **AADI GUPTA** for creating and sharing the radiomics-style numerical dataset
- **Arif Miah** for the original Brain Tumor MRI Dataset
- The medical imaging and machine learning community

## 📧 Contact

For questions or contributions, please open an issue or pull request.
