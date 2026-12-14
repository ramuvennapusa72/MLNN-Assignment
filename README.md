# Comparative Analysis of Random Forest and XGBoost Using Generative AI

## Student Details

- Name: Rama Krishna Reddy Vennapusa
- Student ID: 25024538
- University: University of Hertfordshire
- Course: MSc Data Science and Analytics
- Module: Machine Learning and Neural Networks

## Project Overview

This project evaluates Random Forest and XGBoost for diabetes prediction using two separate implementations developed with the assistance of ChatGPT and Claude.

The main objective is to compare the predictive performance of both machine learning algorithms and evaluate the effectiveness of the two generative AI tools in supporting data preparation, model development and performance analysis.

## Repository Structure

| File | Description |
|---|---|
| ChatGPT_Implementation_.ipynb | ChatGPT-assisted implementation |
| Claude_Implementation_.ipynb | Claude-assisted implementation |
| README.md | Project documentation and execution instructions |
| .gitignore | Git file exclusion configuration |

## Dataset

The medical dataset was provided by the university for this assignment. It contains eight input features and a binary outcome variable indicating diabetes status.

After data cleaning and duplicate removal, 768 records were retained for analysis.

The original dataset is not included in this repository. It should be obtained from the university's assignment resources.

## Methodology

1. Data inspection and cleaning
2. Missing value and invalid value identification
3. Exploratory data analysis
4. Data preprocessing using median imputation
5. Stratified 80:20 and 70:30 train-test splits
6. Random Forest and XGBoost implementation
7. Cross-validation and hyperparameter tuning
8. Model performance evaluation
9. Comparison of ChatGPT and Claude implementations

## Required Libraries

- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- xgboost
- scipy
- openpyxl
- joblib
- jupyter

Install the required libraries using:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn xgboost scipy openpyxl joblib jupyter
```

## Execution Instructions

1. Download or clone this repository.
2. Obtain the original assignment dataset.
3. Place the dataset in the appropriate working directory.
4. Update the dataset path in each notebook if necessary.
5. Open the ChatGPT implementation in Jupyter Notebook.
6. Open the Claude implementation in Google Colab, or adapt any Colab-specific commands for local execution.
7. Run all cells sequentially.
8. Review the generated outputs, performance metrics and visualisations.

## Performance Evaluation

The models are evaluated using the following metrics:

- Accuracy
- Balanced accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- Average precision
- Confusion matrix

## Generative AI Usage

ChatGPT and Claude were used to assist with Python programming, data preprocessing, exploratory data analysis, model implementation, hyperparameter tuning and performance interpretation.

The two implementations are compared to identify differences in coding approaches, analytical depth, computational efficiency and predictive performance.

## Limitations

The analysis is based on a relatively small dataset without external clinical validation. Therefore, the results may not generalise to other populations.

## Disclaimer

This repository was created for academic assessment purposes. The implemented models are not intended for clinical diagnosis or medical decision-making.
