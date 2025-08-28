# Machine Learning from Scratch: Linear & Logistic Regression

This repository contains my first implementations of fundamental machine learning algorithms, built from scratch using only Python and NumPy. The purpose of this project was to gain a deep, foundational understanding of how these models work internally, without relying on high-level libraries like Scikit-learn.

***

## Algorithms Implemented

* **Linear Regression:** A model for predicting continuous numerical values (e.g., salary). The implementation can handle single or multiple features.
* **Logistic Regression:** A model for solving binary classification problems (e.g., pass/fail). The implementation is structured as a Python class and handles multiple features.

***

## Key Concepts Demonstrated

This project covers the core mechanics of training a machine learning model:

* **Gradient Descent:** The iterative optimization algorithm used to find the best model parameters by minimizing a cost function.
* **Cost Functions:** Implementing and understanding Mean Squared Error (for Linear Regression) and Log Loss / Binary Cross-Entropy (for Logistic Regression).
* **Vectorization:** Leveraging NumPy for efficient matrix and vector operations.
* **The Sigmoid Function:** The activation function used in Logistic Regression to map outputs to a probability between 0 and 1.
* **Object-Oriented Programming:** Structuring the Logistic Regression model within a clean, reusable Python class.

***

## How to Run the Code

1.  Clone this repository to your local machine.
2.  Ensure you have Python, NumPy, Matplotlib, and Scikit-learn (for data generation) installed.
3.  Open either `LinearRegression.ipynb` or `LogisticRegression.ipynb` in a Jupyter environment (like Jupyter Lab, Jupyter Notebook, or VS Code).
4.  Run the cells sequentially to see the model training and prediction process.