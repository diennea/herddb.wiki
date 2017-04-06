# Memory usage and configuration

Use the following configuration properties to configure the usage of Heap.

* server.memory.max.limit: maximum amount of memory (in bytes) used by HerdDB. It defaults to maximum heap size configured on the JVM.

* server.memory.data.limit: maximum amount of memory (in bytes) used for buffer data. If not configured will default to 30% of maximum memory available.

* server.memory.pk.limit: same as 'server.memory.data.limit' but stores primary key index data. If not configured will default to 20% of maximum memory available.

* server.memory.planscache.limit: maximum memory used to cache parsed query plans. It defaults to 50MB.

So there are two main memory areas dedicated to stored data and PK buffering: this prevent that full table scans impact on primary keys operations.

# Transactions and use of memory

At the current version all the temporary buffers for transactions are held in memory and are not accounted in the  memory usage. It is not possible to reclaim such space.

# Weak References and caches

HerdDB internally is like a key-value map in which the key is the serialized version of the PK of the table and the value is the serialized version of the remaining part of the record. In order to perform queries data must be deserialized and it is kept in deserialized form in order to boost performances.
This deserialized version is kept in memory using Java Weak References, this way the GC can release this kind of resources if needed

# Temporary resultsets

By default ResultSets are held in memory on the server side, if the number of logical records exceeds a threshold (server.disk.swap.max.records, it default to 5000) the resultset gets swapped to disk and compressed.


# Embedding HerdDB in your JVM

If you are going to embed HerdDB in your application you should take into account that memory is shared, so you will have to tune your JVM by mixing the DB work with your application specific work.
Maybe you will have to set sserver.memory.max.limit in order to put a manual limit on the heap used by the database.

# General JVM tuning configuration suggestions

1) Do not swap. Databases never swap. Give RAM to the SO and to the JVM

2) Use -Xms = -Xmx

3) Tune your GC! and your memory limits
