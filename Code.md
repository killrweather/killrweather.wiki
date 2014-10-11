# KillrWeather App

## Application Modules
  
## Adding The Spark Cassandra Connector To Your Projects
The only dependency required is:

    `"com.datastax.spark"  %% "spark-cassandra-connector" % "1.1.0-alpha3"`

and possibly slf4j. The others in [KillrWeatherBuild.scala](http://github.com/killrweather/killrweather/blob/master/project/KillrWeatherBuild.scala) 
are there for other non Spark (core and streaming) and Cassandra code.