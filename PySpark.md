## Helper function to create readers

```python
def ks(ks):
    def reader(table):
        return sql.read.format("org.apache.spark.sql.cassandra").options(keyspace=ks, table=table).load()
    return reader
```


