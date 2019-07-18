### INDEX<a name='index'></a>
+ [index as datetime](#t1)
+ [Filter Column Except certains - Retrun DF](#t2)
+ [Applay Logic in datetime](#t3)
+ t4
## [index as datetime](#index)<a name='t1'></a>

```python
df = pd.read_csv('test.csv',index_col='date_time')
df.index = pd.to_datetime(df.index)
```

## [Filter Column Except certains - Retrun DF](#index)<a name='t2'></a>

```python

df = df.filter(['price'])
```

## [Apply Logic in datetime](#index)<a name='t3'></a>

```python

 logic_rule = {
        'col1'  : 'sum',
         'col2'  : 'min',
         'col3'  : 'mean',
        }
    df = df.resample ('D' ).apply(logic_rule)
```


+ https://pandas.pydata.org/pandas-docs/stable/getting_started/basics.html

Function	|Description
---|---
count	|Number of non-NA observations
sum|	Sum of values
mean|	Mean of values
mad|	Mean absolute deviation
median	|Arithmetic median of values
min|	Minimum
max|	Maximum
mode|	Mode
abs	|Absolute Value
prod|	Product of values
std	|Bessel-corrected sample standard deviation
var	|Unbiased variance
sem|	Standard error of the mean
skew|	Sample skewness (3rd moment)
kurt|	Sample kurtosis (4th moment)
quantile|	Sample quantile (value at %)
cumsum	|Cumulative sum
cumprod	|Cumulative product
cummax|	Cumulative maximum
cummin|	Cumulative minimum