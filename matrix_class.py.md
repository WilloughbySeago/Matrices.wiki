# matrix_class.py

This contains the class "Matrix" and several functions relating to it. These are documented below:

***
### Classes
`Matrix(rows, cols, mat=[])`

This is a class of matrices

`rows`: `int` - the number of rows the matrix will have. This is overwritten by the number of rows that `mat` has if `mat` is given.

`cols`: `int` - the number of columns the matrix will have. This is overwritten by the number of columns that `mat` has if `mat` is given.

`mat`: `list` - this is the actual array where the numbers are stored. It must be a list of lists.
***

### Class functions:
* `create()`

This function is called by the `__init__()` function of the matrix class. Its purpose is to populate the list that stores the actual matrix. If no list is given in the 