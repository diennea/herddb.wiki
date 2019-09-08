### THIS IS ONLY A DRAFT

## Server deployment types

There are several ways to run HerdDB server.
Initially HerdDB was designed to run the server inside the same JVM of the client application, but soon we needed to run the server in standalone mode, initially for standard reference benchmarks (like YCSB) and then for production usage.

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