### 2003 The Google File System
* files are huge by traditional standards. Multi-GB files are common. Most files are mutated by appending new data rather than overwriting existing data.
* it supports the operations create, delete, open, close, read, write, snapshot, and record append.
* files are divided into fixed-size chinks. Each chunk is identified by an immutable and globally unique 64 bit chunk handle assigned by the master at the time of chunk creation.
* The master maintains all file system metadata including namespace, access control, mapping from files to chunks, and current location of chunks. The master loads chunks location at master startup and whenever a chunkserver joins the cluster.
* clients do not read and write file data through the master. Instead, a client asks the master which chunkservers to interact with for file data operations.
* the control flow of a write operation:
1. The client asks the master which chunkserver holds the current lease for the chunk and the location of the other replicas.
2. The master replies with the identity of primary and secondary replicas. The client caches this data for future mutations. It needs to contact the master again only if primary becomes unreachable of the lease expires.
3. The client pushes the data to all the replicas. Each chunkserver stores the data in a LRU buffer cache until the data is used or aged out.
4. Once all the replicas have acknowledged receiving the data, the client sends a write request to the primary. The request identifies the data pushed earlier to all of the replicas. The primary assigns consecutive serial numbers to all the mutations it receives, possibly from multiple clients, which provides the necessary serialization. It applies the mutation to its own local state in serial number order.
5. The primary forwards all the write requests to all secondary replicas. Each secondary applies mutations in the same serial number order assigned by the primary.
6. The secondaries all reply to the primary indicating that they have completed the operation.
7. The primary replies to the client. In case of error in any replica, client retries the mutation again from step 3 a few times and then from step 1.
* Each master operation acquires a set of locks before it runs. It requests read locks in parent directories and write lock on file. The read lock is enough to protect from parent directory deletion. This locking scheme allows concurrent writes on files under same directory.

### 2004 MapReduce: Simplified Data Processing on Large Clusters
* the runtime system takes care of partitioning the input data, scheduling the program execution across a set of machines, handling machine failures, and managing the remote communication.
```
map(string key, string value) {
  foreach word w in value {
    EmitIntermediate(w, "1");
  }
}

reduce(string key, iterator values) {
  int result=0;
  foreach string v in values {
    result+=ParseInt(v);
  }
  Emit(AsString(result));
}
``` 
* MapReduce computation is frequently used to solve problems like count words, distributed, grep, count of url access frequency, reverse web-link graph, count of frequent words in a set of documents, distributed sort.
* How it works:
1. The MapReduce library splits the input files into M pieces of 64 MB per piece. It starts many copies of the program in a cluster of machines.
2. One of the copies is the master and the rest are workers. There are M map tasks and R reduce tasks. The master picks idle workers and assign a task to execute.
3. A worker who is assigned a map task reads the input piece, parses key/value pairs, and passes the pairs to the user-defined map function. The intermediate key/value pairs are buffered in memory.
4. Periodically, the buffered pairs are written to local disk into R partitions. The file locations are reported to the master, and the master forwards these locations to reduce workers.
5. When a reduce worker is notified of the locations, it reads and sort the data by the intermediate keys.
6. The reduce worker iterates over the sorted data and for each unique key, it passes the key and list of values to the user-defined reduce function. The output of the reduce function is appended to a final output file for this reduce partition.
7. When all map and reduce tasks are completed, the master wakes up the user program returning the final R output files.  

### 2006 Bigtable: A Distributed Storage System for Structured Data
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
