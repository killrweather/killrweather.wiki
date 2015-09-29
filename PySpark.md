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

```python
us_stations = stations[ stations.country_code == "US"]
```