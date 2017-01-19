# Memory usage and configuration

Use the following configuration properties to configure the usage of Heap.

* server.memstore.table.limit: maximum amount of memory (in bytes) used for a single table. it defaults to 300 MB

* server.memstore.globallimit.hi: hi watermark on memory usage. calculated as percent on server.maxmemory.reference, it defaults to 40%

* server.memstore.globallimit.low: low watermark on memory usage. calculated as percent on the high watermark

* server.maxmemory.reference: overall limit on memory usage. it defaults to maximum heap size configured on the JVM

So there is a per-table limit, above that limit 'clean' data loaded in memory will be unloaded. This will prevent your table to be fully loaded in memory during a full table scan.

There is a global threshold, overallMaximumLimit =  server.maxmemory.reference * server.memstore.globallimit.hi / 100, when the JVM reports an total heap usage above this threshold HerdDB will start to try to reclaim resources as long as the memory usage does not reach a lower watermark, calculated as overallMaximumLimit * server.memstore.globallimit.low / 100.

First we try to unload clean pages, if it is not enough HerdDB will perform a checkpoint in order to make all "dirty" pages become 'clean' and let the memory watcher release resources,

# Transactions and use of memory

At the current version all the temporary buffers for transactions are held in memory and are not accounted in the per-table memory usage. It is not possible to reclaim such space.

# Weak References and caches

HerdDB internally is like a key-value map in which the key is the serialized version of the PK of the table and the value is the serialized version of the remaining part of the record. In order to perform queries data must be deserialized and it is kept in deserialized form in order to boost performances.
This deserialized version is kept in memory using Java Weak References, this way the GC can release this kind of resources if needed

# Temporary resultsets

By default ResultSets are held in memory on the server side, if the number of logical records exceeds a threshold (server.disk.swap.max.records, it default to 5000) the resultset gets swapped to disk and compressed.


# Embedding HerdDB in your JVM

If you are going to embed HerdDB in your application you should take into account that memory is shared, so you will have to tune your JVM by mixing the DB work with your application specific work.
Maybe you will have to set server.maxmemory.reference in order to put a manual limit on the heap used by the database.

# General JVM tuning configuration suggestions

1) Do not swap. Databases never swap. Give RAM to the SO and to the JVM

2) Use -Xms = -Xmx

3) Tune your GC! and your memory limits
