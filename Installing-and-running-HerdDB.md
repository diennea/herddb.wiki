### THIS IS ONLY A DRAFT

This page describes HerdDB deploying modes and how to configure the JDBC client for each one

## Server deployment modes

HerdDB was primarily designed to run server and client inside the same JVM application (embedded mode) but it can also
run with the server in standalone mode with external client connecting to it. This is mainly due to the requirement to support standard reference benchmarks (like YCSB), but it's also fully supported for production.

This means that you can run the server in standalone mode, as you would do with MySQL, PostgreSQL or any other database, but you can also deploy the server inside the same process of the client application, like SQLLite, RocksDB, BerkeleyDB.

Note that HerdDB can be deploy in a fully replicated environment both in "embedded mode" and "standalone mode".

### Notes about replication

HerdDB supports replication for these two main use-cases:
- high-availability: replicate data between nodes to prevent the loss of data in case of machine failure
- scalability: scale up performances by adding multiple nodes

Beware that for the "scalability" point to be true you must remember that HerdDB scales out evenly only if you have many tablespaces, because all of the data of a single tablespace must reside on a single node.
Having a single tablespace with ten replicas won't buy you more "performances", but only more copies of the data. on the contrary, the more tablespaces you have the more you can achieve a good spreading of load across the nodes.

## Recipes

### Running server for tests
(embedded, in memory only data, no journal)

### Standalone mode
(standalone single process, data on local disk, metadata on local disk, journal on local disk)

### Replicated mode
(multi processes on different machines, data on local disks of server, matadata on ZooKeeper, journal on BookKeeper)

### Embedding in the client application
(running a simple, non distributed, application, with embedded server, is trivial)
(describe the challenges of packaging and running the server together with the client application, the client application typically will be a distributed application, describe how the client talk with the servers, ZK and the Bookies)

### Running on docker
Currently we do not have any reported usage of HerdDB in production on docker. Its core components (ZooKeeper and BookKeeper) are ready for the cloud and they are known to be used in production by a large number of companies.

(describe point of attention to run herddb on fire and forget machine, eg. which part of herd need to be persisted)
