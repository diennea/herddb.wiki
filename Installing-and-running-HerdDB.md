### THIS IS ONLY A DRAFT

## Server deployment types

There are several ways to run HerdDB server.

Initially HerdDB was designed to run the server inside the same JVM of the client application, but soon we needed to run the server in standalone mode, initially for standard reference benchmarks (like YCSB) and then for production usage.

You can run the server in standalone mode, as you would do with MySQL, PostgreSQL or any other database, but you can also start the server inside the same process of the client application, like SQLLite, RocksDB, BerkeleyDB....
You will be able to run a fully replicated environment even in "embedded mode".

Beware that HerdDB supports replication for these two important use-cases:
- high-availability: replicate data in order not to lose data in case of machine failure
- scalability: have good performances in spite of having a larger database

For the 'scalability' point you must remember that HerdDB scales out well only if you have many tablespaces, because currently all of the data of a tablespace must reside on a single server, so if you have many tablespaces you can achieve a good spreading of load across the servers, having a single tablespace with ten replicas won't buy you more "performances", but only more copies of the data.

This page describes all of the operating modes and how to configure the JDBC client.

## Running server for tests
(embedded, in memory only data, no journal)


## Standalone mode
(standalone single process, data on local disk, metadata on local disk, journal on local disk)

## Replicated mode
(multi processes on different machines, data on local disks of server, matadata on ZooKeeper, journal on BookKeeper)

## Embedding in the client application
(running a simple, non distributed, application, with embedded server, is trivial)
(describe the challenges of packaging and running the server together with the client application, the client application typically will be a distributed application, describe how the client talk with the servers, ZK and the Bookies)


## Running on docker
Currently we do not have any reported usage of HerdDB in docker or in cloud environments. Its core components (ZooKeeper and BookKeeper) are ready for the cloud and they are known to be used in production by a large number of companies.
HerdDB server will run in a cloud environment correctly as soon as you can give a persistent storage for data, please start any discussion or create an issue if you come into problems or you want any suggestion.