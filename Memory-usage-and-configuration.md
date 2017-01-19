# Memory usage and configuration

Use the following configuration properties to configure the usage of Heap.

* server.memstore.table.limit: maximum amount of memory (in bytes) used for a single table. it defaults to 300 MB

* server.memstore.globallimit.hi: hi watermark on memory usage. calculated as percent on server.maxmemory.reference, it defaults to 40%

* server.memstore.globallimit.low: low watermark on memory usage. calculated as percent on the high watermark

* server.maxmemory.reference: overall limit on memory usage. it defaults to maximum heap size configured on the JVM

So there is a per-table limit, above that limit 'clean' data loaded in memory will be unloaded. This will prevent your table to be fully loaded in memory during a full table scan.

There is a global threshold, overallMaximumLimit =  server.maxmemory.reference * server.memstore.globallimit.hi / 100, when the JVM reports an total heap usage above this threshold HerdDB will start to try to reclaim resources as long as the memory usage does not reach a lower watermark, calculated as overallMaximumLimit * server.memstore.globallimit.low / 100.

First we try to unload clean pages, if it is not enough HerdDB will perform a checkpoint in order to make all "dirty" pages become 'clean' and let the memory watcher release resources,

# Embedding HerdDB in your JVM

If you are going to embed HerdDB in your application you should take into account that memory is shared, so you will have to tune your JVM by mixing the DB work with your application specific work.
Maybe you will have to set server.maxmemory.reference in order to put a manual limit on the heap used by the database.

# General JVM tuning configuration suggestions

1) Do not swap. Databases never swap. Give RAM to the SO and to the JVM
2) Use -Xms = -Xmx
3) Tune your GC! and your memory limits
4) Maybe you will have to tune the max direct limit size