# Development Environment 

## Environment Setup
### Java 
KillrWeather requires Java 7 or higher. Please at least have the latest version of Java 7.
* [Installing on OSX](http://www.java.com/en/download/help/mac_install.xml)
* [Installing on Linux](http://www.java.com/en/download/help/linux_x64_install.xml)
* [Installing on Windows](http://www.java.com/en/download/help/windows_manual_download.xml#download)

### Scala 
We will use version 2.10.4
* [Installing Scala](http://www.scala-lang.org/download/install.html)

### SBT: Scala Build Tool  
We will be building and running with SBT 0.13.6
* [Download SBT V0.13.6](http://www.scala-sbt.org/download.html)  
* [Installing SBT manually](http://www.scala-sbt.org/0.13/tutorial/Manual-Installation.html)
* [Installing SBT on Mac](http://www.scala-sbt.org/0.13/tutorial/Installing-sbt-on-Mac.html) (I recommend the manual install)
* [Installing SBT on Windows](http://www.scala-sbt.org/0.13/tutorial/Installing-sbt-on-Windows.html)
* [Installing SBT on Linux](http://www.scala-sbt.org/0.13/tutorial/Installing-sbt-on-Linux.html)

### Setup of Intellij
run

    sbt gen-idea


Extra: [SBT Docs](http://www.scala-sbt.org/0.13/docs/index.html)

### Apache Cassandra  
All you should have to do is download Cassandra 2.1 and open the tar.
* [Download Apache Cassandra 2.1.0](http://cassandra.apache.org/download/)
* [OPTIONAL] Add CASSANDRA_HOME: Many ways to do this. A simple method is to open (or create if you don't have one) ~/.bash_profile and add a Cassandra env to your path $CASSANDRA_HOME/bin

   `export CASSANDRA_HOME=/Users/helena/cassandra  `
   `PATH=$CASSANDRA_HOME/bin:$JAVA_HOME/bin:$SBT_HOME/bin:$SCALA_HOME/bin$PATH`
  
* Start Cassandra 

    `sudo ./apache-cassandra-2.1.0/bin/cassandra`
 
### Apache Kafka
We will be using the Embedded Kafka server from the Spark Cassandra Connector's `embedded` artifact. No setup required, everything is handled in runtime.