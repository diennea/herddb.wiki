Custom SQL reference

This page covers SQL reference for custom SQL syntax for Herd specific model

CREATE TABLESPACE TABLESPACENAME,'property:value','property:value'....
ALTER TABLESPACE TABLESPACENAME,'property:value','property:value'....

Supported properties
- leader: the ID of the node which is designed as 'leader' for the tablespace
- replica: comma separated list of the IDs of the nodes which are designed to replicate data for the tablespace, the leader MUST be included in this list
- expectedReplicaCount: the number of expected replica node for the tablespace, in case of underreplication HerdDB will assign new nodes to the replica
- wait: time to wait in milliseconds for the leader of the tablespace to start the tablespace (available only for the CREATE TABLESPACE COMMAND)



Note: property names are not case sensitive. Tablespace names and Node IDs are case sensitive

