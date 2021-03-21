## Designing Data-Intensive Applications 
#### Martin Kleppmann

### 2 Data models and query languages

### 3 Storage and retrieval

#### Data Structures That Power Your Database
Hash indexes make up the core. "hash" is used since it refers to splitting data, its not a hash like in cryptography.

Hash tables are just offests in bytes (goto offset and start reading there rather than 0 all the time)
key offset
1   0
2   64
13  568
...


##### SStables / LSM trees
Sorted string table/log structured merge tree.

Key value store index that merges pages of a ledger in the background over time.
Leveldb, rocksdb, Cassandra, H Base. This is a new approach to indexing data storage. 

+
Extremely fast writes, no index processing in real time (its in the background).
Smaller and simpler dbs are very easy to deal with.

-
Lower predictability, because compaction takes place in the background rather than as a part of the transaction.
Has the database gets bigger, compaction gets more complicated. This is less true of b trees.

B trees

B trees are older and more tried and true. 
These are the most widely used indexes, are the default on most RDBMSs. 
Each page of this index has references to ranges of key vals. In the range, a reference to an child page is made.
1x5y10
 |
 x - 2,3,4

Most databases can fit into a b tree that is three or four levels deep.

Usually, LSM is faster write. B tree is faster read.
But this is highly dependent on the data, sometimes experimentation with both is a good idea. 


Other 
Heap file indexes can be helpful. Including covering indexes, which store a key, several values in one file, then point to the heap for other row information.

Multi dimensional indexes are useful for multidimensional queries (like geospatial data, lat & long). R Trees are common for this. Postgis uses GiST to produce r trees. Hyperdex is an example of a multi-indexed database that can run across multiple dimensions..

Fuzzy indexes for things like full text search are also important. Lucene is an example of an index that that is based on edit distance. Lucy uses finite state automaton to pull this off.

In memory databases are faster because they do not have to encode their data for the disk, not because they exist in memory as opposed to the disk.

future? -> https://www.sciencedirect.com/book/9780857098030/advances-in-non-volatile-memory-and-storage-technology

#### Transaction Processing or Analytics?

A transaction refers to a read or write that is performed on demand, rather than processed in batch.

online transaction processing, OLTP.
online analytic processing, OLAP.

_this is a spectrum more than a black and white thing._
OLTP - few records, lower latency/downtime tolerance, _used to record decisions, usually for the user_
OLAP - few-many records, higher latency latency/downtime tolerance, _used to make decisions, usually for the organization_

Databse - usually OLTP
Data Warehouse - OLAP

#### Data Warehousing







