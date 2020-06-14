This page will go through datatypes in general (very briefly) then will go through the datatypes used in my kaggle projects.

Before looking at the datatypes used in my projects, I'll show you how to find out what types of data you have in your files. After you have read in a data file using a pandas method (ex: read_csv()), you can examine the datatypes by using the following:

data.dtype - this will tell you the datatype of each column in a dataframe.

data.info() - this gives you information about a dataframe including the index dtype and column dtypes, non-null values and memory usage. This method also shows the number of non-null values in each column. we also have the value of rangeindex provided for the index axis

#### int64

Int64 dtype is for integers. 

#### object

Object dtype is for string or mixed data. 


#### float64

Float64 is for floating point numbers. 