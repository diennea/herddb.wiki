# Special tablespaces and tables

## The 'default' tablespace

When you install a new HerdDB cluster you get a tablespace named 'default'.
This is not a 'special' tablespace. The only particular thing is that is the tablespace in use when you do not explicitly specify a tablespaces on tools, on JDBC connections or in SQL queries.

Beware that this is a real tablespace and it has a *leader* node, if the leader node is offline you will not be able to issue queries on it.

## The nodeid tablespace

Every node in the system as an unique id, assigned from the configuration file or auto-generated at the first boot of the node.
If you want to issue a query directly to a specific node you can use its id as a tablespace.
This special tablespace will contain only system tables which deal which the status of the node, like *SYSCONFIG* or *SYSCLIENTS*

In order to have the list of clients connected to a specific node issue this query:
`SELECT * FROM mynode.SYSCLIENT`

In order to have the local configuration of a node issue this query:
`SELECT * FROM mynode.SYSCONFIG`

## Global System tables

This is the list of system tables which contain data global data:
* *systablespaces*: list of every tablespace
* *systablespacereplicastate*: status of each tablespaces (one record per replica)
* *sysnodes*: list of nodes

## Tablespace-aware System tables

* *systables*: list of tables of a tablespaces
* *syscolumns*: list of columns of a table
* *sysindexes*: list of indexed columns of each table
* *sysindexcolumns*: list of columns of each index
* *systablestats*: runtime statistics of a table
* *systransactions*: running transactions on a tablespace
* *syslogstatus*: position in the commit log (useful to see if a follower is in sync with the leader)

## Node-aware System tables
* *sysclients*: current connections
* *sysconfig*: current node configuration
* *sysstatements*: current running statements in the node

