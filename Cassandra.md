### Adding new changes to schema
* DO NOT use any of these statements:
  * DROP TYPE
  * ALTER TYPE type_name RENAME old_field_name TO new_field_name
  * DROP TABLE
  * ALTER TABLE table_name DROP column_name
* DO NOT make changes in PRIMARY KEY
  * do not add columns in the primary key
  * do not make changes in a user-defined type used as primary key

### Recommended Limits
* A cluster should have under 200 tables and you might see errors above 500 tables
* A node can handle 6,000 transactions/second/core and up to 4 TB of data
* A table partition should have under 100,000 rows
* A table partition disk size should be under 100 MB
* A single column value is limited to 2 GB (1 MB is recommended)
* A table row should be under 2 MB

### Designing a table
* Choose a compaction strategy: SizeTieredCompactionStrategy, LeveledCompactionStrategy, TimeWindowCompactionStrategy
* Define a primary key including a partition key
* Define the ordering of primary keys WITH CLUSTERING ORDER BY (key1 DESC, key2 ASC)
* UDT is User Defined Type.
* UDF is User Defined Function. It can be written on Java or Javascript.
* UDA is User Defined Aggregate.
* A table using counters can only have the Primary Key columns and the counter column.

### Designing a materialized view
* 

### About a node
* Each node has 128 vnodes. Adding a new node copies many vnodes in parallel from other nodes.
* Each node initiates a gossip round every second picking 1 to 3 nodes to communicate the cluster metadata. Nodes do not track which nodes they gossiped with prior.
* During gossip, a node sends a collection of Endpoint States. The state has a Heartbeat State containing node start time and a counter. The state also contains an Application State with a status of bootstrap, normal, leaving, removing.
* Snitch reports a node's rack and datacenter to create a topology. There are many types of snitches:
  * Local: SimpleSnitch, PropertyFileSnitch, GossipingPropertyFileSnitch, DynamicSnitch
  * Cloud: Ec2Snitch, Ec2MultiRegionSnitch, GoogleCloudSnitch, CLoudstackSnitch
* A replication factor of 3 is a best practice. You can lower the replication factor to 0 when you do not want data from one country to be replicated to other regions.
* Consistency Levels are LOCAL_ONE, LOCAL_QUORUM, QUORUM, EACH_QUORUM, ALL. Increasing the consistency causes an increase in  latency and might cause an unavailable database.
* Coordinator node keeps failed writes for a default of 3 hours and it re-sends this pending data when the destination node comes online again. This is known as Hinted Handoff.
* A read with consistency level ALL makes the coordinator requests the data from one node and request a checksum from the other nodes, if the checksums dont match, then the coordinator requests the data from all nodes, select the most recent, updates the invalid nodes, and return response to client. This is know as Read Repair.
* To read a partition, there is an in-memory "Partition Summary" with Partition Key Range and Partition Index Offset value. Then, there is a file "Partition Index" containing Partition Key and Byte Offset. Finally, it opens the SSTable file and reads from the offset to get the requested partition. 
* Deleting a row does not really delete the row, instead it is marked as tombstone for a default of 10 days. After this period, the data is actually deleted during the Compaction process.

### About transactions
* INSERT, UPDATE, and DELETE in a single row are almost like an ACID transaction, remember quorum will only give you eventual consistency.
* Lightweight Transactions
* Batch Operations are useful to insert the same row in multiple tables like products_by_name and products_by_category.

### About collections
* LIST can contain duplicates
* SET has unique values returned sorted ascending
* MAP has key-value pairs returned sorted ascending
* FROZEN<collection> treats the collection as a blob so a change to the collection needs to include all the elements every time.


