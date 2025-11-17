📌 Project Overview

The goal of this pipeline is to take raw text data and convert it into a format suitable for training machine-learning models. The notebook performs:

✔ Data loading
✔ Missing value handling
✔ Text preprocessing (cleaning, stopwords, tokenization)
✔ Feature extraction (TF-IDF)
✔ Dimensionality reduction (PCA)
✔ Oversampling for imbalance (RandomOverSampler)
✔ Model training using SVM / LinearSVC
✔ Hyperparameter tuning
✔ Model evaluation and saving outputs

This pipeline is suitable for classification problems involving large text datasets.

🗂 Pipeline Steps
1. Handling Missing Values

✔Loads the dataset (train2.csv)

✔Removes or imputes missing text fields

✔Ensures dataset consistency before preprocessing

2. Text Cleaning

Includes:

✔Lowercasing

✔Removing numbers, punctuation, and special characters

✔Normalizing whitespace

3. Stopwords Removal

Uses:

✔nltk.stopwords

✔punkt tokenizer

✔Ensures that uninformative words are removed to improve model performance.

4. Text Representation – TF-IDF Vectorization

✔Converts cleaned text into numerical vectors

✔Uses TF-IDF to handle high-dimensional sparse text features

5. Dimensionality Reduction (PCA)

✔Applies Principal Component Analysis (PCA)

✔Reduces TF-IDF space to a smaller, dense representation

✔Speed improves, less overfitting

✔Saved output: X_reduced_member6.npy

6. Handling Class Imbalance

✔Applies RandomOverSampler to balance target classes before training the SVM model.

7. Classification – SVM / LinearSVC

✔Trains multiple variations:

✔Standard SVM

✔LinearSVC models

✔With and without resampling

✔With hyperparameter tuning using GridSearchCV

✔This section identifies the best classifier for text classification tasks.

8. Model Evaluation

Metrics include:

✔Accuracy

✔Precision

✔Recall

✔F1-score

✔Confusion matrix

📁 File Structure
├── FULL_PIPELINE.ipynb     # Complete ML/NLP pipeline notebook
├── train2.csv              # Input dataset (not included if private)
├── X_reduced_member6.npy   # PCA-transformed data (generated in pipeline)
└── README.md               # Documentation (this file)

🔧 Requirements

✔Install dependencies before running the notebook:

✔pip install numpy pandas scikit-learn nltk imbalanced-learn


✔Download required NLTK resources:

✔import nltk
✔nltk.download('stopwords')
✔nltk.download('punkt')

🚀 How to Run

✔Clone the repository

✔git clone <repo-url>
✔cd <repo-folder>


✔Open the notebook

✔jupyter notebook FULL_PIPELINE.ipynb


✔Run each cell in order to reproduce the entire pipeline.

📌 Notes

✔The notebook is designed for educational + production-like workflows.

✔PCA-reduced features are saved externally for reuse.

✔You can plug in any text dataset by adjusting the file paths.
