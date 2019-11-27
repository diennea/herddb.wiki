# HerdDB JDBC Drivers

HerdDB comes with JDBC Drivers, that allow to connect to a standalone server, an HerdDB cluster or even to start an in-memory only server.

## JDBC Drivers dependency

Add a dependency to the JDBC Driver using your favourite dependency management system

[Search on Maven central for latest and greatest version](https://mvnrepository.com/artifact/org.herddb/herddb-jdbc)

Alternatively use the FAT/Uber JDBC Jar provided inside the release package (you could find it also on Maven)

## In memory server for tests
In order to start an embedded server for unit tests just use the following configuration:
- JDBC URL: jdbc:herddb:local
- JDBC Driver classname: herddb.jdbc.Driver
- Username: sa
- Password: hdb

## In memory server but with persistent data
In order to start an embedded server and persist data just use the following configuration:
- JDBC URL: jdbc:herddb:localhost:7000?server.start=true&server.data.dir=PATH_TO_DIRECTORY
- JDBC Driver classname: herddb.jdbc.Driver
- Username: sa
- Password: hdb

## Standalone server
In order to connect to an existing server use the following configuration:
- JDBC URL: jdbc:herddb:servername:port   (default server/port is jdbc:herddb:localhost:7000)
- JDBC Driver classname: herddb.jdbc.Driver
- Username: sa
- Password: hdb

## Cluster
In order to connect to an existing cluster use the following configuration:
- JDBC URL: jdbc:herddb:zookeeper:zkConnectionString/herddb   (default is jdbc:herddb:zookeeper:localhost:2181/herddb)
- JDBC Driver classname: herddb.jdbc.Driver
- Username: sa
- Password: hdb

## Authentication
You can use username/password authentication as JDBC allows, but secured environments are expected to use Kerberos/GSSAPI using JAAS (TODO - write docs). 
