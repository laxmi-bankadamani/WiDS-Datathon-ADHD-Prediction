# WiDS Datathon – ADHD and Sex Prediction

## Project Overview

This project was developed as part of the Women in Data Science (WiDS) Datathon. It focuses on predicting ADHD diagnosis outcomes and sex-related labels using demographic, quantitative metadata, and functional brain connectivity data.

The project explores machine learning techniques to process high-dimensional datasets and build classification models for multiple prediction targets.

## Objectives

- Explore and preprocess demographic, quantitative, and functional connectome data.
- Combine multiple data sources using participant identifiers.
- Handle missing values and prepare features for model training.
- Develop machine learning models for predicting multiple target variables.
- Compare model performance using a validation dataset.

## Dataset

The project uses data provided for the WiDS Datathon, including:

- Categorical metadata
- Quantitative metadata
- Functional connectome matrices
- Training labels

The prediction targets are:

- `ADHD_Outcome`
- `Sex_F`

**Note:** The original participant-level datasets are not included in this repository. Obtain the datasets through the authorized WiDS Datathon source and place the required CSV files in the project directory before running the notebook.

## Methodology

### 1. Data Loading and Integration
- Load categorical, quantitative, and functional connectome datasets.
- Merge the datasets using `participant_id`.
- Integrate training labels with the training features.

### 2. Data Preprocessing
- Handle missing values.
- Prepare demographic and functional connectivity features.
- Apply feature scaling.
- Perform outlier handling as implemented in the notebook.

### 3. Model Development

The notebook experiments with:

- Ridge Classifier
- Logistic Regression
- MultiOutputClassifier for multi-target prediction

### 4. Model Evaluation

The models are evaluated using a train-validation split and a custom weighted F1 scoring approach.

The model comparison is used to identify the better-performing approach within the validation setup.

## Technology Stack

| Category | Tools |
|---|---|
| Programming Language | Python |
| Data Processing | Pandas, NumPy |
| Machine Learning | Scikit-learn |
| Visualization | Matplotlib, Seaborn |
| Development Environment | Jupyter Notebook |

## Project Structure

```text
WiDS-Datathon-ADHD-Prediction/
│
├── final_WiDS.ipynb
├── requirements.txt
├── .gitignore
└── README.md
```

## Getting Started

### Prerequisites

- Python 3.x
- Jupyter Notebook
- Required WiDS Datathon datasets

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
cd WiDS-Datathon-ADHD-Prediction
```

### 2. Install Dependencies

```bash
pip install -r requirements.txt
```

### 3. Add the Dataset Files

Place the authorized dataset CSV files in the project directory using the filenames referenced in the notebook.

### 4. Run the Notebook

```bash
jupyter notebook final_WiDS.ipynb
```

Run the notebook cells sequentially to execute the data preparation, model training, and evaluation workflow.

## Important Note

This project is an academic machine learning exercise developed for the WiDS Datathon. Its predictions are not intended for clinical diagnosis or medical decision-making.

## Author

**Laxmi Bankadamani**

GitHub: [laxmi-bankadamani](https://github.com/laxmi-bankadamani)
