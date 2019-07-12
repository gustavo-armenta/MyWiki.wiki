Problems of Distributed Systems
- Network delay, fault
- Garbage Collector
- A system that uses single-leader replication needs to ensure there is one leader, not several (split brain).
- Coordination services like Apache ZooKeeper and etcd are often used to implement distributed locks and leader election.
- Apache Curator help by providing higher-level recipes on top of ZooKeeper
