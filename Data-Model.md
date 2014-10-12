# Weather Data Model
You can find any schema creation scripts [here](https://github.com/killrweather/killrweather/tree/master/data)
Basic schema for creation of Cassandra keyspace and tables for storing raw weather data from ISD-lite hourly files.

* weather_station: Lookup table for weather station by code. For this data file, we combine two fields in the format xxxxxx:yyyyy This is a composite of US Air Force Datsav3 station number and National Climatic Data Center(NCDC) WBAN number. If the number is all 9's (99999) it is not a station tracked by the USAF or NCDC. Since there isn't 100% overlap, we use both numbers for complete coverage. 

`     CREATE TABLE weather_station (`
        `id text PRIMARY KEY,  // Composite of Air Force Datsav3 station number and NCDC WBAN number`
        `name text,            // Name of reporting station`
        `country_code text,    // 2 letter ISO Country ID`
        `state_code text,      // 2 letter state code for US stations`
        `call_sign text,       // International station call sign`
        `lat float,            // Latitude in decimal degrees`
        `long float,           // Longitude in decimal degrees`
        `elevation float       // Elevation in meters`
     `);`


* raw_weather_data: 
