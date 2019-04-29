For info on YCSB and how to use it to make the bench, see [this page]( https://github.com/diennea/herddb/wiki/Benchmark-HerdDB:-YCSB-usage).

Please not that Mysql version was bumped to 5.7 and a new script (using YCSB) was developed to automatically executes the benchmarks. See [this page]( https://github.com/diennea/herddb/tree/master/ycsb-runner) for more details. 

### Tools and system used
This bench compares the throughput of **HerdDB 0.8.0**, **HerdDB 0.9.0** and **MYSQL 5.7.24** on different disk subsystems (SSD and SAS 15K HDD). To maintain repeatable results each bench has been performed multiple times on the same machine (CentOS 7 physical machine with 32GB of RAM and 8 CPU cores) starting each time with an empty table. The data-set can be fully saved in-memory by both applications (1000000 recordcount and operationcount). All the data regarding HerdDB 0.8.0 is taken from a [previously run benchmark](https://github.com/diennea/herddb/wiki/Benchmark-results:-HerdDB-0.8.0).

Please note that this bench has been used as a tool for the development of HerdDB and a more scientific analysis/real-world data approach is needed to correlate the results to real-world scenarios. For example, the access pattern of your application may differ heavily from the ones used in the benches.


You will find the my.cnf and other configuration files used for HerdDB, YCSB and Mysql in the footnotes.

## Results
