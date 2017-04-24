[YCSB](https://github.com/brianfrankcooper/YCSB/) is a popular benchmark tool for NoSQL and SQL DB. It have ready adapters for different NoSQL DB like Cassandra, Mongo, Redis and others.

YCSB comes with 6 out of the box workloads, each testing a different common use case

* Workload A: Update heavy workload This workload has a mix of 50/50 reads and writes. An application example is a session store recording recent actions.
* Workload B: Read mostly workload This workload has a 95/5 reads/write mix. Application example: photo tagging; add a tag is an update, but most operations are to read tags.
* Workload C: Read only This workload is 100% read. Application example: user profile cache, where profiles are constructed elsewhere (e.g., Hadoop).
* Workload D: Read latest workload. In this workload, new records are inserted, and the most recently inserted records are the most popular (95/5 read/insert mix). Application example: user status updates; people want to read the latest.
* Workload E: Short ranges. In this workload, short ranges of records are queried, instead of individual records (95/5 read/insert mix). Application example: threaded conversations, where each scan is for the posts in a given thread (assumed to be clustered by thread id).
* Workload F: Read-modify-write (50/50 read/read-modify-write mix)

## Prerequisite

You will need both herddb and YCSB installed to test HerdDB performance.

Download a release pack of herd and unzip it

```
mkidr /opt/herddb
unzip herd-services-X.X.X.zip /opt/herddb/
```

You may want to configure the jdk and memory usage of the server:

```
vim /opt/herddb/bin/setenv.sh
```
* edit the JAVA_HOME properties
* edit the JAVA_OPTS properties (set the memory with -Xmx, -Xms options)

### YCSB

[install](https://github.com/brianfrankcooper/YCSB#getting-started)