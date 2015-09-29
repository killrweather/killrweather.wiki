### Start PySpark 

You should be able to simply `bin/dse pyspark`.  You can also specify a spark master or specific cassandra host like the following:

```bash
bin/dse pyspark --master spark://127.0.0.1:7077 --conf spark.cassandra.connection.host=127.0.0.1
```

If you're feeling ambitious, you can have pyspark launch in a Jupyter notebook by setting the following before launching pyspark:

```bash
export PYSPARK_DRIVER_PYTHON=ipython PYSPARK_DRIVER_PYTHON_OPTS="notebook"
```

Be aware though, you'll need iPython + Jupyter installed for this to work.  

### Create a SQL Context

```python
from pyspark.sql import SQLContext
sql = SQLContext(sc)
```

### Helper function to create readers (easier than specifying the class every time)

```python
def ks(ks):
    def reader(table):
        return sql.read.format("org.apache.spark.sql.cassandra").options(keyspace=ks, table=table).load()
    return reader
```

### Load a dataframe for the weather stations using our helper function

```python
t = ks("isd_weather_data")
stations = t("weather_station")
```

You can examine the structure of a dataframe:

```python
print stations
```

We can filter by any column by using the array syntax:

```python
us_stations = stations[ stations.country_code == "US"]
```

# Use select to limit fields


```python
us_limited = us_stations.select("id", "state_code")
print us_limited
```


```python
us_limited.groupBy("state_code").count().show()
```

We can mix SQL & DataFrames easily

```python
us_limited.registerTempTable("us_limited")
sql.sql("select * from us_limited where state_code = 'AR'").show()
```

**Notebooks only**: To visualize our data, we can use Pandas & matplotlib.  We can optionally use seaborn to make matplotlib look more awesome.

```bash
pip install pandas matplotlib seaborn
```

```python
%matplotlib inline
```
```python
import pandas
import seaborn
```


```python
us = us_limited.groupBy("state_code").count().toPandas()
```


```python
us.plot(kind="bar")
```


```python

```



```python
us = us_limited.groupBy("state_code").count().sort("count", ascending=False).limit(10).toPandas()
```


```python
seaborn.barplot(x="state_code", y="count", data=us)
```


