# Weather Data Model
You can find any schema creation scripts [here](https://github.com/killrweather/killrweather/tree/master/data)
Basic schema for creation of Cassandra keyspace and tables for storing raw weather data from ISD-lite hourly files.

## Full Time Series Schema
[The CQL](https://github.com/killrweather/killrweather/blob/master/data/create-timeseries.cql)

## Tables
### raw_weather_data
[The CQL](https://github.com/killrweather/killrweather/blob/master/data/create-timeseries.cql#L31-L47)

     CREATE TABLE raw_weather_data (
       weather_station text,    // Composite of Air Force Datsav3 station number and NCDC WBAN number
       year int,                // Year collected
       month int,               // Month collected
       day int,                 // Day collected
       hour int,                // Hour collected
       temperature double,       // Air temperature (degrees Celsius)
       dewpoint double,          // Dew point temperature (degrees Celsius)
       pressure double,          // Sea level pressure (hectopascals)
       wind_direction int,      // Wind direction in degrees. 0-359
       wind_speed double,        // Wind speed (meters per second)
       sky_condition int,       // Total cloud cover (coded, see format documentation)
       sky_condition_text text, // Non-coded sky conditions
       one_hour_precip double,   // One-hour accumulated liquid precipitation (millimeters)
       six_hour_precip double,   // Six-hour accumulated liquid precipitation (millimeters)
       PRIMARY KEY ((weather_station), year, month, day, hour)
    ) WITH CLUSTERING ORDER BY (year DESC, month DESC, day DESC, hour DESC);

### weather_station
Lookup table for weather station by code. For this data file, we combine two fields in the format xxxxxx:yyyyy This is a composite of US Air Force Datsav3 station number and National Climatic Data Center(NCDC) WBAN number. If the number is all 9's (99999) it is not a station tracked by the USAF or NCDC. Since there isn't 100% overlap, we use both numbers for complete coverage. 

    CREATE TABLE weather_station (
       id text PRIMARY KEY,  // Composite of Air Force Datsav3 station number and NCDC WBAN number`
       name text,            // Name of reporting station`
       country_code text,    // 2 letter ISO Country ID`
       state_code text,      // 2 letter state code for US stations`
       call_sign text,       // International station call sign`
       lat float,            // Latitude in decimal degrees`
       long float,           // Longitude in decimal degrees`
       elevation float       // Elevation in meters`
    );

 