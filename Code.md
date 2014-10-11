# KillrWeather App

## Language & Build
KillrWeather is written in [Scala](http://www.scala-lang.org). It uses [SBT](http://www.scala-sbt.org) to build, similar to the [Spark Cassandra Connector](https://github.com/datastax/spark-cassandra-connector), which is used as a primary dependency for easy integration of Spark and Cassandra in a Scala or Java application. 
  
# Extra Stuff
## Adding The Spark Cassandra Connector To Your Projects
The only dependency required is:

    `"com.datastax.spark"  %% "spark-cassandra-connector" % "1.1.0-alpha2"`

and possibly slf4j. The others in [KillrWeatherBuild.scala](https://github.com/killrweather/killrweather/blob/master/project/KillrWeatherBuild.scala) 
are there for other non Spark (core and streaming) and Cassandra code.