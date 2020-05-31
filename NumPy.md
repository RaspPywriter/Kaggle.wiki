## Wine Analysis
This is the page for all the NumPy code I used in the wine analysis.

### np.sum()
Official documentation for this code is here: [NumPy Sum](https://numpy.org/doc/stable/reference/generated/numpy.sum.html?highlight=sum#numpy.sum)
This command has several parameters:
numpy.sum(a, axis=None, dtype=None, out=None, keepdims=<no value>, initial=<no value>, where=<no value>)[source]¶
#### a
These are the items to sum. 
#### axis
There are two options axis = 0 - this is adding elements by column, and if you have a 1 dimensional array this is your only option. Axis 1 = adding elements by row. The actual explanation is about NumPy collapsing the matrices, but if you follow this (row = axis 1, column = axis 0) it's a good starting point. 