# matrix_class.py

This contains the class "Matrix" and several functions relating to it. These are documented below:

***
### Classes
* `Matrix(rows, cols, mat=[])`

`rows`: `int` - the number of rows the matrix will have. This is overwritten by the number of rows that `mat` has if `mat` is given.

`cols`: `int` - the number of columns the matrix will have. This is overwritten by the number of columns that `mat` has if `mat` is given.

`mat`: `list` - this is the actual array where the numbers are stored. It must be a list of lists.

This is a class of matrices
***

### Class methods:
* `create()`

This function is called by the `__init__()` function of the matrix class. Its purpose is to populate the list that stores the actual matrix. If no `mat` is given when the object is created then the matrix will automatically be a zero matrix.

* `show()`

This function will print the information that the matrix contains so a matrix with `mat = [[1, 2, 3], [4, 5, 6], [7, 8, 9]]` will be printed as:

```
[1 2 3]

[4 5 6]

[7 8 9]
```

This function attempts to account for column width by making all columns as large as the widest column.

* `dim()`

This function prints the dimensions in the standard format of `rows x columns`

* `is_square()`

Returns `True` if the matrix is square (number of rows = number of columns) and `False` otherwise.

* `add(other)`

`other`: `int`, `float`, `complex`, `Matrix`

This function performs addition. If `other` is a scalar (`int`, `float` or `complex`) then this will add the scalar to every element of the matrix. If it is a matrix it will perform matrix addition.

* `mult(other)`

`other`: `int`, `float`, `complex`, `Matrix`

This function performs addition. If `other` is a scalar then this will multiply every element of the matrix by the scalar. If it is a matrix it will perform matrix multiplication.

* `tow_x_two_det()`

This function is used internally in the `det()` function but can be used. It will return the determinant of a 2 x 2 matrix.

* `cofactor(row, col)`

`row`: `int` in [0, number of rows]

`col`: `int` in [0, number of columns]

This function will return the cofactor of the element with the row and column number given.

* `minor(row, col)`

`row`: `int` in [0, number of rows]

`col`: `int` in [0, number of columns]

This function will return the minor of the element with the row and column number given.

* `det()`

WORK IN PROGRESS - DOES NOT CURRENTLY WORK

* `transpose()`

This function returns the transpose of the matrix.

* `reshape(row, col)`

`row`: `int`

`col`: `int`

This function will change the dimensions of the matrix so that it has a given number of rows and columns. This means that the matrix must start and finish with the same number of elements. The value of `rows * cols` before must be the same as the value of `row * col` that is the target

* `to_list()`

This function returns a list of every component of the matrix.

* `elementwise(function, other=None)`

`function`: `function` - single variable in other is None or two variables if other is not None

`other`: `int`, `float`, `complex`, `matrix`

If other is None then this will apply the function to every element of the matrix. If other is a scalar `function(element, other)` will be performed for every element of the matrix. If other is a matrix then `function(element from self, element from other)` will be performed for every element in the matrix.

* `mat_mean()`

This function returns the mean of all elements in the matrix.

* `mat_sum()`

This function returns the sum of all elements in the matrix.

* `to_vec()`

This function takes a 1 x n or an n x 1 matrix and returns an n-dimensional [Vector](https://github.com/WilloughbySeago/Matrices/wiki/vector_class.py).

* `mat_is_equal(other)`

`other`: `Any`

returns `True` if `other` is equal to `self` and `False` otherwise.
***

### Functions

* `identity(dimension)`

`dimension`: `int`

This function creates a dimension x dimension identity matrix.

* `from_range(rows, cols, start=0)`

`rows`: `int`

`cols`: `int`

`start`: `int` - 0 is the default

This function creates a rows x cols matrix filled with numbers `start`, `start + 1`, `start + 2` etc.

* `from_list(components, rows, cols)`

`components`: `list`

`rows`: `int`

`cols`: `int`

This function creates a matrix of the given dimensions and populates it with the elements in components. `rows * cols` must be the same as `len(components)`.

* `from_vec(vec)`

`vec`: `Vector`

This function will take an n-dimensional vector and return it as a 1 x n matrix.

* `rotate(angle, axis=`z`, dim=3)`

`angle`: `float` - the angle to rotate by (positive is anticlockwise, negative is clockwise)

`axis`: `x`, `y` or `z` - the axis to rotate around

`dim`: `2` or `3`

This function returns a `dim` x `dim` rotation matrix for rotation by `angle` around the `axis`-axis.