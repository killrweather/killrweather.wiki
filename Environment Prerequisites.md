# Development Environment 

## Environment Setup
### Java - Version 7.latest or higher 
Download & Install: [OSX](http://www.java.com/en/download/help/mac_install.xml) | [Linux](http://www.java.com/en/download/help/linux_x64_install.xml) | [Windows](http://www.java.com/en/download/help/windows_manual_download.xml#download)

### Scala - Version 2.10.4
[Download & Install Scala](http://www.scala-lang.org/download/install.html)

### SBT: Scala Build Tool - Version  0.13.6 
* [Download](http://www.scala-sbt.org/download.html)  
* Install: [Manually](http://www.scala-sbt.org/0.13/tutorial/Manual-Installation.html) (recommended) | [Mac](http://www.scala-sbt.org/0.13/tutorial/Installing-sbt-on-Mac.html) | [Windows](http://www.scala-sbt.org/0.13/tutorial/Installing-sbt-on-Windows.html) | [Linux](http://www.scala-sbt.org/0.13/tutorial/Installing-sbt-on-Linux.html)
* Extra Info: [SBT Docs](http://www.scala-sbt.org/0.13/docs/index.html)

### Setup of Intellij
run

    sbt gen-idea

### Apache Cassandra  - Version 2.1.0 
* [Download Apache Cassandra 2.1.0](http://cassandra.apache.org/download/) and open the tar.
* OPTIONAL: Add CASSANDRA_HOME env var. For linux/mac:

   `export CASSANDRA_HOME=~/cassandra  `
   `PATH=$CASSANDRA_HOME/bin:$JAVA_HOME/bin:$SBT_HOME/bin:$SCALA_HOME/bin$PATH`
  
* Start Cassandra 

    `sudo ./apache-cassandra-2.1.0/bin/cassandra`
 
### Apache Kafka
We will be using the Embedded Kafka server from the Spark Cassandra Connector's `embedded` artifact. No setup required, everything is handled in runtime.