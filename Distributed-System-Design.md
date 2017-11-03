### CAP Theorem
At most only 2 of 3 properties are possible in a Distributed System
* Consistency: every read receives the most recent write
* Availability: every read receives a non-error response 
* Partition Tolerance: system continues to operate despite message drops and communication failures between nodes

Real-world applications restricted by CAP Theorem
* Consistency, Partition Tolerance: BigTable, HBase, MongoDB, Paxos protocol
* Availability, Partition Tolerance: Dynamo, Cassandra, Voldemort, CouchDB
* Consistency, Availability: RDBMS (master/slave), HDFS

Consistency Quorum
* Write Quorum happens when a write is successful in N/2+1 nodes.
* Read Quorum happens when a read is successful in N/2 nodes ensuring you hit at least one server with latest write quorum.

Two-Phase Commit
* It is used by RDBMS (master/slave)

### Election Algorithm
Many distributed systems usually have one process to act as coordinator. If the coordinator crashes then an election takes place to identify the new coordinator
1. P sends an election message to all higher numbered processes
2. If no one responds then P becomes coordinator
3. If a higher number process answers, it takes over the election process

### Byzantine Failures
Disk crashes, network congestion, Operating System patching, corrupted system. To handle k failures, the system needs 2k+1 nodes so the system can respond with k+1 successful replies.

### Checkpoints
Every node creates a snapshot from time to time. To recover we need to construct a consistent global state from local states

### Gossip Protocol
It handles joining and removing servers

### Network delay
* A distance of 1000 miles adds a minimum network delay of 10 ms constrained by speed of light
* The longest distance between 2 cities in the world is around 12,500 miles
* San Francisco to Moscow is 6,000 miles

### Distributed Hash Tables
DHTs characteristically emphasize the following properties:
* Autonomy and decentralization: the nodes collectively form the system without any central coordination.
* Fault tolerance: the system should be reliable (in some sense) even with nodes continuously joining, leaving, and failing.
* Scalability: the system should function efficiently even with thousands or millions of nodes.
* An overlay network is used where each node knows only about a minimum number of neighbor nodes to perform searches in O(logN) where N is number of nodes.

### Merkle Tree
For large data replication, slice in data chunks, and then create a hash of every chunk. Hashes are shared between nodes so every node knows what hash changed and downloads the new chunk.