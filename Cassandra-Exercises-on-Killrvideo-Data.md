# Cassandra only exercises

These exercises assume that you have DataStax Enterprise Installed. 

#### Start Cassandra and Verify

From the `<DSE home dir>/bin` directory, start Cassandra with Spark:

```
./dse cassandra -k
```

Change directories to `~killrweather/data`

Type the follwing command to open CQL Shell:

```
~/dse/bin/cqlsh
```

You can see the keyspaces installed:

```
show keyspaces;
```

#### create keyspace and tables for our tutorial

```
source 'load-timeseries.cql';
```

Verify the keyspace was added:

```
show keyspaces;
```

Switch active keyspace context:

```
use isd_weather_data ;
```

List out all tables installed:

```
show tables;
```

View just one:

```
show table weather_station;
```

Now load some data to work with:

```
source 'load-timeseries.cql';
source 'use-with-cassandra-2.0.11-or-2.1.1.cql';

COPY raw_weather_data (wsid, year, month, day, hour, temperature, dewpoint, pressure, wind_direction, wind_speed, sky_condition, one_hour_precip, six_hour_precip)
FROM 'load/sfo-nyc-mia-lax-chi-2008-2014.csv';
```

We can now verify what data is present:

```
SELECT hour, temperature
FROM raw_weather_data
WHERE wsid = '724940:23234'
AND year = 2008
AND month = 6
and day = 1;

SELECT hour, temperature
FROM raw_weather_data
WHERE wsid = '724940:23234'
AND year = 2008
AND month = 6
and day = 1;

SELECT hour, temperature
FROM raw_weather_data
WHERE wsid = '724940:23234'
AND year = 2008
AND month = 6
AND day = 1
AND hour > 5 AND hour < 8;

SELECT avg(temperature)
FROM raw_weather_data
WHERE  wsid = '724940:23234'
AND year = 2008;

SELECT max(temperature)
FROM raw_weather_data
WHERE  wsid = '724940:23234'
AND year = 2008;

SELECT count(temperature)
FROM raw_weather_data
WHERE  wsid = '724940:23234'
AND year = 2008;

SELECT sum(one_hour_precip)
FROM raw_weather_data
WHERE  wsid = '724940:23234'
AND year = 2008;

SELECT one_hour_precip
FROM raw_weather_data
WHERE  wsid = '725030:14732'
AND year = 2008;
```
