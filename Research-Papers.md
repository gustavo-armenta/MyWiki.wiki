### 2003 The Google File System
*

### 2004 MapReduce: Simplified Data Processing on Large Clusters
* 

### 2006 Bigtable: A Distributed Storage System for Structured Data
* petabytes of data across thousands of commodity servers
* the map is indexed by row key, column key, and timestamp
* different versions of a cell are stored in decreasing timestamp order, so that the most recent version can be read first
* the client can specify to keep last N versions of cell, or to keep versions from last N days
* there are wrappers to allow a Bigtable to be used as input source and output target for MapReduce jobs
* SSTable file format contains ordered immutable map from keys to values. An index is stored at the end of the file.
* Bloom filter allows to ask whether an SSTable contain any data for a specified row/column pair. Most lookups for non-existent rows or columns do not need to touch disk.
* Google File System is used to store log and data files
* Google Chubby is used as distributed lock service. Each directory or file can be used as a lock, and reads and writes to a file are atomic.
* A cluster with 500 tablet servers averages 2 MB/s reads and writes per server. Overall, the system could handle 1 GB/s operations partially due to saturated network links

### 2013 Scaling Memcache at Facebook
*
