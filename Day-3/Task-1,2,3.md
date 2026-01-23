✅ DAY-3: NumPy Essentials for Machine Learning 
🔹 Why NumPy is used in Machine Learning?
NumPy is used in Machine Learning because ML works mainly with numbers.
# NumPy:
1.Stores numerical data efficiently
2.Performs fast mathematical operations
3.Uses less memory
4.Is required by most ML libraries
👉 Without NumPy, Machine Learning algorithms cannot work efficiently.
🔹 Why NOT Python Lists?
# Python lists:
1.Are slow for large numerical data
2.Do not support mathematical operations easily
3.Are not optimized for ML calculations
👉 That is why NumPy arrays are preferred over Python lists.
🔹 NumPy Arrays
A NumPy array is a collection of numbers stored in rows and columns.
# In Machine Learning:
1.Rows represent data samples
2.Columns represent features
# Example:
1.150 flowers (rows)
2.4 features (columns)
 ✅ Task-1: Load Dataset Values into NumPy Arrays
Numerical values such as:
1.Sepal Length
2.Sepal Width
3.Petal Length
4.Petal Width
are stored in NumPy arrays so that calculations can be done easily.
# code using Numpy
import numpy as np
# Example NumPy array (Iris features)
X = np.array([
    [5.1, 3.5, 1.4, 0.2],
    [4.9, 3.0, 1.4, 0.2],
    [4.7, 3.2, 1.3, 0.2]
])
👉 NumPy array stores numerical data efficiently.
🔹 What is this actually?
This is a NumPy array that represents Iris flower measurements.
1.Each row = one flower
2.Each column = one feature
✅ Task-2: Perform Basic Mathematical Operations like Max,Min, Average etc...
✅ Task-3: Prepare Feature and Target Arrays
# Feature Array (X)
Contains flower measurements:
1.Sepal Length
2.Sepal Width
3.Petal Length
4.Petal Width
# Target Array (y)
Contains flower type:
1.Iris-setosa
2.Iris-versicolor
3.Iris-virginica
# code
y = np.array([
    "Iris-setosa",
    "Iris-setosa",
    "Iris-setosa"
])
