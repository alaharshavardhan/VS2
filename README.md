# Mathematics & Statistics for Machine Learning

## Study-time Statistics

### Project Description

This project performs mathematical and statistical
analysis of students' daily study hours and quiz marks
using Python.

### Objectives

- Calculate mean and median.
- Calculate population and sample variance.
- Calculate standard deviation.
- Perform dot product calculations.
- Calculate covariance and correlation.
- Implement gradient descent.
- Analyze outliers.
- Handle constant vectors and division by zero.

### Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib

### Dataset

The project uses eight paired observations of
daily study hours and quiz marks.

Data provenance:
The values are synthetic sample data supplied
in the Week 2 assignment instructions.

### Statistical Analysis

Calculated mean, median, population variance,
sample variance and standard deviation.

### Mathematical Operations

Performed dot product, covariance and
Pearson correlation calculations.

### Gradient Descent

Implemented gradient descent using learning rates
0.01 and 0.1.

Generated a loss versus iterations graph
to compare convergence.

### Outlier Analysis

Changed the final study-hour value from 5 to 25
and compared mean, median and variance.

### Constant Vector Testing

Tested a constant vector containing eight values
of 5 and handled zero standard deviation.

### Testing

Tested normal data, mean, median, outliers,
constant vectors, zero division and dot product.

Refer to test_analysis.py for test cases.

### How to Run

Install dependencies:

pip install numpy pandas matplotlib

Run the programs:

python study_data.py
python statistics_analysis.py
python mathematical_operations.py
python gradient_descent.py
python outlier_analysis.py
python constant_vector.py
python test_analysis.py

### Limitations

The dataset is small and synthetic.
Correlation does not establish causation.
The analysis is intended for educational purposes.
## Hands-On Code Walkthrough

A separate `walkthrough/` folder is included to reproduce the practical examples from the Week 2 study material.

It contains:
- `lesson.py` – NumPy basics, array operations, and weight updates.
- `statistics_workshop.py` – Statistical calculations and outlier analysis.
- `learn_one_weight.py` – Gradient descent implementation.
- `guided_practice.py` – Eight guided mathematical and statistical exercises.
- `walkthrough_notes.md` – Observations and explanations of the exercises.

### Run the Walkthrough

Navigate to the walkthrough folder:


cd walkthrough

Run the Python programs:


python lesson.py
python statistics_workshop.py
python learn_one_weight.py
python guided_practice.py


### Dependencies

pip install numpy


All examples use the supplied study-material inputs and demonstrate practical applications of mathematics and statistics in machine learning.
