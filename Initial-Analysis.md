This page will go through the initial analysis steps that were taken in my Kaggle projects. 
### Wine Review, Chicago Crime, NFL Analysis
Both the wine review and Chicago crime projects use the same imports and file types.
### Package Imports
Before starting to analyze the data, you will need to import different packages so that you can perform the analysis. 

Start with the basics (we use the alias of np and pd to make our lives easier and limit out typing - two letters versus 5 or 6):
import numpy as np
This will allow you to use NumPy code in your notebook. NumPy is a package for scientific computing in Python. For our purposes, we will be using the np.sum method (explained here [[Numpy Sum|Numpy-in-Wine-Analysis]]. 

import pandas as pd 
This import statement brings in pandas. There are several pandas packages that will be used throughout the analysis so it is not divided into a neat subsection like it is for NumPy.

### Reading in a file
Of course the first step is to read in the file.  There are several different file types that can be read in pandas such as Tab-Separated (TSV), Excel, Pickle, Fixed-Width Table. For wine analysis, I am reading in a csv file, therefore I need to use the read_csv() method.

### CSV Files
Comma-delimited files, so these are files where the values are separated by commas. This is the kind of file that was used in the wine review analysis. To load csv files in pandas:
pd.read_csv('path to file') --> Since this is a method from pandas, we need to use pd in front of the command so that it is clear we are using a method from the pandas library.

While all we need is the path, there are many optional parameters we can add - 48 to be exact! So I'm not going to go over all of them, but a few that I have used (not in this project but in others):
#### names
You use this parameter to give names to your columns.
#### dtype
You can specify datatypes, this is useful if your columns are labeled as objects but you want them to numerical. It is good to know you can change the datatypes when reading in the file. This is especially true if you have a huge file, I had one where it could not be read because there were over 100 columns and they were all objects. You can also change from int64 to int8 as another example if the file won't open when you use the read_csv() command. There is more information about pandas datatypes here [[pandas datatypes|pandas-datatypes]].

Read more at the official documentation page:
[pandas csv documentation](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html)

#### Once the data loads, it's time to gather preliminary information:

So when you load your data, you set a variable (ex: data) --> data = pd.read_csv('path to file'), you can use several methods in initial analysis. 

#### head and tail methods

One important aspect is to see what the data looks like. This will let you see if the data looks as expected, and also to see what you want to return, you might be able to drop some columns. Also, you may see that you need to perform some operations on the data. 

data.head() - defaults to return the first 10 rows of data.

data.tail() - defaults to return the last 10 rows of data.

#### shape method

Determining the shape of the data is very important, you need to know how many rows and columns are in the dataset. This helps in understanding how to approach the data, if there are millions of rows it can make data manipulation very hard, if not impossible.

data.shape will return the number of rows and columns in the dataset.

#### describe() method

data.describe() runs several statistical methods on the dataset: count, mean, standard deviation, minimum value, value at the 25th percentile, value at the 50th percentile, value at the 75th percentile, maximum value.



