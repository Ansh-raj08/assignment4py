Name: Ansh Raj
Course: BCA ( AI & DS )
Section: A
Roll No.: 2501060133
Sr No.: 54
Subject: Problem solving with python 
Assignment No.: 4
Question (a): Explain the key features of NumPy and highlight the major differences between NumPy arrays and Python lists with appropriate examples
--> Key Features of NumPy

NumPy (Numerical Python) is a powerful Python library used for numerical and scientific computing. It provides fast and efficient data structures and tools for performing mathematical operations on large datasets.

 Key Features
	1.	N-Dimensional Array Object (ndarray)
NumPy provides a powerful multi-dimensional array that stores elements of the same data type, enabling faster computation.
	2.	High Performance & Speed
NumPy operations are implemented in C, making them much faster than regular Python loops.
	3.	Vectorization
Allows mathematical operations to be performed on entire arrays without using explicit loops.
	4.	Broadcasting
Enables arithmetic operations between arrays of different shapes.
	5.	Mathematical Functions
Offers a wide range of functions for linear algebra, statistics, Fourier transformations, etc.
	6.	Memory Efficiency
NumPy arrays take less memory compared to Python lists due to homogeneous data storage.
	7.	Integration with Other Libraries
Works seamlessly with libraries like Pandas, Matplotlib, SciPy, and scikit-learn.
Differences between NumPy Arrays and Python Lists (Bullet Form)
	•	Data Type
	•	NumPy arrays store elements of the same data type
	•	Python lists can store different data types
	•	Performance
	•	NumPy arrays are much faster due to C-based implementation
	•	Python lists are slower for numerical operations
	•	Memory Usage
	•	NumPy arrays take less memory
	•	Python lists take more memory
	•	Mathematical Operations
	•	NumPy allows direct element-wise operations (vectorization)
	•	Python lists require loops for calculations
	•	Dimensions
	•	NumPy supports multi-dimensional arrays
	•	Python lists are one-dimensional unless nested
	•	Broadcasting
	•	NumPy supports broadcasting
	•	Python lists do not support broadcasting
	•	Function Support
	•	NumPy provides many mathematical and statistical functions
	•	Python lists have limited numerical functions
	•	Usage
	•	NumPy is used in scientific computing, AI, ML, data analysis
	•	Python lists are used for general-purpose programming
  Example: 
  1. Python list 
     list1 = [1, 2, 3]
list2 = [4, 5, 6]

result = []
for i in range(len(list1)):
    result.append(list1[i] + list2[i])

print(result)
2. NumPy Array
    import numpy as np

arr1 = np.array([1, 2, 3])
arr2 = np.array([4, 5, 6])

result = arr1 + arr2
print(result)

Question (b): 
Program: Create 1D and 2D arrays and display their properties
import numpy as np

# Create a one-dimensional array
arr1d = np.array([10, 20, 30, 40, 50])

# Create a two-dimensional array
arr2d = np.array([[1, 2, 3],
                  [4, 5, 6]])

# Display 1D array details
print("One-Dimensional Array:")
print(arr1d)
print("Shape:", arr1d.shape)
print("Dimensions:", arr1d.ndim)
print("Data Type:", arr1d.dtype)

print("\n-----------------------------\n")

# Display 2D array details
print("Two-Dimensional Array:")
print(arr2d)
print("Shape:", arr2d.shape)
print("Dimensions:", arr2d.ndim)
print("Data Type:", arr2d.dtype)
Output: 
One-Dimensional Array:
[10 20 30 40 50]
Shape: (5,)
Dimensions: 1
Data Type: int64

-----------------------------

Two-Dimensional Array:
[[1 2 3]
 [4 5 6]]
Shape: (2, 3)
Dimensions: 2
Data Type: int64
