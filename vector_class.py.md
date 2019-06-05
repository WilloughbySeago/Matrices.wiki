# vector_class.py

This contains the class "Vector" and several functions relating to it. These are documented below:

***

### Classes

* `Vector(vec)`

`vec`: `list`

This creates a vector with each item in `vec` becoming an element of the vector.

***

### Class methods

* `dot_prod(other)`

`other`: `Vector` of the same dimensions as `self`

This function returns the dot product of two vectors

* `cross_prod(other)`

`other`: 3D `Vector`

`self` must be 3D. This function returns the cross product of `self` and `other`.

* `vec_add(other)`

`other`: `Vector` of the same dimension as `self`

This function returns the sum of the two vectors.

* `vec_mult(scalar)`

`scalar`: `int`, `float`, `complex`

This function returns the result of scalar multiplication of the vector by `scalar`.

* `mag()`

This function returns the magnitude of the vector

* `unit()`

This function returns a unit vector in the direction of the given vector

* `angle(other)`

`other`: `Vector` of the same dimension as `self`

This returns the angle between `self` and `other`

* `elementwise(function)`

`function`: `function`

This performs the function on each element of the vector and returns the result

* `vec_mean()`

This returns the mean of all of the elements in the vector

* `vec_sum()`

This returns the sum of all of the elements in the vector

* `vec_is_equal(other)`

`other': `Any`

returns `True` if `other` is equal to `self` and `False` otherwise.