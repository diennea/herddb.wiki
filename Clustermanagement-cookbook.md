# Managing your cluster from the command line

Using herddb-cli.sh you can manage tablespace metadata and modify the configuration even without having any server running.
Yes, because in order to execute "ALTER TABLESPACE" commands the client needs a server to be up and running.
Since 0.10.0 the CLI will write and read directly to the ZooKeeper ensemble.

## Reference guide for command line cluster management functions

### List tablespaces

`bin/herddb-cli.sh -x jdbc:herddb:zookeeper:localhost:2181/herd --list-tablespaces`