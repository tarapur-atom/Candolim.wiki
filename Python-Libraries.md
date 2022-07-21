# Numpy
* numpy is linear algebra library for Python, the reason it is so important for Data Science with Python is that almost all of the libraries in the PyData Ecosystem rely on NumPy as one of their main building blocks. Numpy is also incredibly fast, as it has bindings to C libraries.. Some of the most important aspects of Numpy are vectors, arrays, matrices, and number generation.
* StackOverflow posts - https://stackoverflow.com/questions/993984/what-are-the-advantages-of-numpy-over-regular-python-lists 
* Vectors are strictly 1-d arrays and matrices are 2-d (but you should note a matrix can still have only one row or one column). Use np.array(vector(list) or matrix(lists in list))
* Built-in Methods - There are lots of built-in ways to generate Arrays
  * arange - Return evenly spaced values within a given interval. np.arange(0,3) returns array([0,1,2]). np.arange(0,10,3) returns an array with range o to 10 with width of 3, i.e. array([0,3,6,9])
  * zeros and ones - Generate arrays of zeros or ones. np.zero() / np.ones()
  * np.eye(x) - identity matrix of base x
  * np.linspace(0,5,10) - array from 0 to 5 with 10 equally spaced float numbers 
  * array_name.random.(choose a method)
  * array_name.reshape(rows, columns)
  * array_name.min(), array_name.max() give min and max value in an array
  * array_name.argmin() gives index value of the min value in an array. same for max value. 

# Pandas
* pandas - data processing, CSV file I/O (e.g. pd.read_csv)
  * pd.merge - 
  * pd.pivot_table - 
* openpyxl - using dataset files where multiple excel files are involved. pandas will throw error in processing multiple excel files if openpyxl is not installed. 

# matplotlib

# seaborn

# statsmodels
* statsmodels is Python library built specifically for statistics. Statsmodels is built on top of NumPy, SciPy, and matplotlib, but it contains more advanced functions for statistical testing and modeling that you won't find in numerical libraries like NumPy or SciPy. It enables linear regression, hypothesis testing, generalized liner models (GLMs) and generalized estimating equations (GEEs). (https://www.statsmodels.org/stable/index.html)

# scikit-learn
* Scikit-learn is a free machine learning library for Python. It features various algorithms like support vector machine, random forests, and k-neighbours, and it also supports Python numerical and scientific libraries like NumPy and SciPy. (https://scikit-learn.org/stable/about.html)