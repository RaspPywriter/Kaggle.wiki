This page will go through the initial analysis steps that were taken in the wine reviews analysis. 
## Package Imports
Before starting to analyze the data, you will need to import different packages so that you can perform the analysis. 

Start with the basics:
import numpy as np
This will allow you to use NumPy code in your notebook. NumPy is a package for scientific computing in Python. For our purposes, we will be using the np.sum method (explained here [[Numpy Sum|Numpy-in-Wine-Analysis]]. 

import pandas as pd 
We use the alias of np and pd to make our lives easier (it's better to type two letters than 5 or 6).
## Reading in a file
Of course the first step is to read in the file.  There are several different file types that can be read in pandas.
### TSV Files
Tab-separated files. 
### CSV Files
Comma-delimited files, so these are files where the values are separated by commas. This is the kind of file that was used in the wine review analysis. To load csv files in pandas:
pd.read_csv('path to file') --> so pd in this case 