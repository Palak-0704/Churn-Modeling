# Churn Modeling Project

This project demonstrates customer churn prediction using machine learning and deep learning techniques. The dataset used is `Churn_Modelling.csv`.

## Project Structure

- `Churn_Modelling.csv` — Dataset containing customer information and churn labels.
- `churn.ipynb` — Jupyter notebook with all data analysis, preprocessing, model building, and evaluation steps.

## Workflow Overview

1. **Data Loading & Exploration**
   - Load the dataset and perform exploratory data analysis (EDA).
   - Check for missing values, duplicates, and class distribution.

2. **Data Preprocessing**
   - Drop unnecessary columns (`RowNumber`, `CustomerId`, `Surname`).
   - Encode categorical variables (`Geography`, `Gender`) using one-hot encoding.
   - Split data into features and target (`Exited`).
   - Train-test split and feature scaling.

3. **Model Building**
   - Build and train a neural network using TensorFlow/Keras.
   - Evaluate model performance using accuracy and loss plots.

4. **Evaluation**
   - Predict on test data and calculate accuracy.
   - Visualize training history (loss and accuracy curves).

## Requirements

- Python 3.x
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- tensorflow

Install dependencies with:

```
pip install pandas numpy matplotlib seaborn scikit-learn tensorflow
```

## Usage

1. Open `churn.ipynb` in Jupyter Notebook or VS Code.
2. Run the cells sequentially to reproduce the analysis and model training.

## Results

- The notebook provides model accuracy and visualizations for loss and accuracy during training.
- You can further tune the model or try different algorithms for improved performance.

## License

This project is for educational purposes.
