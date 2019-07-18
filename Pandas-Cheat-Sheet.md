### INDEX<a name='index'></a>
+ [index as datetime](#index as datetime)
+ [Filter Column Except certains - Retrun DF](#Filter Column Except certains - Retrun DF)
+ [Applay Logic in datetime](#Apply Logic in datetime)

## [index as datetime](#index)<a name='index as datetime'></a>

```python
df = pd.read_csv('test.csv',index_col='date_time')
df.index = pd.to_datetime(df.index)
```

## [Filter Column Except certains - Retrun DF]<a name='Filter Column Except certains - Retrun DF'></a>

```python

df = df.filter(['price'])
```

## [Apply Logic in datetime](#top)<a name='Apply Logic in datetime'></a>

```python

 logic_rule = {
        'col1'  : 'sum',
         'col2'  : 'min',
         'col3'  : 'mean',
        }
    df = df.resample ('D' ).apply(logic_tick)
```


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