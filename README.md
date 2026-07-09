# Pima Diabetes Classification

This project demonstrates a simple decision tree classification workflow using the Pima Indians Diabetes Dataset.

<img width="2000" height="1000" alt="diabetes" src="https://github.com/user-attachments/assets/b49fd69f-a1c8-44ca-9eab-a5f86a95e6a6" />

## Project Overview

The notebook trains a Decision Tree Classifier to predict whether a patient is likely to have diabetes based on medical measurements such as:

- Pregnancies
- Glucose level
- Blood pressure
- Skin thickness
- Insulin
- BMI
- Diabetes pedigree function
- Age

## Files

- `DecisionTreeClassification.ipynb` - Jupyter notebook containing the full workflow
- `diabetes.csv` - Dataset used for training and testing
- `diabetes.png` - Visualized decision tree output

## Requirements

Install the following Python packages if they are not already available:

```bash
pip install pandas scikit-learn matplotlib graphviz pydotplus
```

## How to Run

1. Open the notebook in Jupyter Notebook or VS Code with the Python extension.
2. Run the cells in order.
3. The notebook will:
   - load the dataset
   - preprocess the data
   - split it into training and testing sets
   - train a decision tree classifier
   - evaluate accuracy
   - visualize the tree

## Dataset Source

The dataset is based on the Pima Indians Diabetes Database and is commonly used for binary classification tasks.

## Result

The model produces an accuracy score based on the test set and visualizes the decision tree structure for interpretation.
