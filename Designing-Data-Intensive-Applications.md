## Designing Data-Intensive Applications 
#### Martin Kleppmann

### chapter 2 data models and query languages

SStables / LSM trees
Extremely similar key value store that merges pages in the background over time.
Sorted string table/log structured merge tree. Level, rocks, Cassandra, Big Corey, h Base I'll use a similar structure. This is a new approach to indexing data storage. Lower predictability with a faster best case scenario, because compaction takes place in the background rather than as a part of the transaction. Has the database gets bigger, compaction gets more complicated. This is less true of b trees. 

B trees
B trees are older and more tried and true. These are the most widely used indexes, are the default on most RDBMSs. Pages with ranges. As pages become too full they are split into smaller pages. Most databases can fit into a b tree that is three or four levels deep.

LSM is faster write. B tree is faster read.
But this is highly dependent on the data, sometimes experimentation with both is a good idea. 


Other 
Heap file indexes can be helpful. Including covering indexes, which store a key, several values in one file, then point to the heap for other information.

Multi dimensional indexes are especially useful for geospatial data.you can combine values then use a regular b tree, but an r tree is more common. Postgis uses GiST to produce r trees. Hyperdex is an example of a multi-indexed database that can run across multiple dimensions. There are uses outside of geospatial data.

Fuzzy indexes for things like full text search are also important. Lucene is an example of an index that that is based on edit distance. Lucy uses finite state automaton to pull this off.

As ram becomes cheaper and more plentiful, in memory data bases are becoming more popular. Some in memory databases use the disk only as a recovery mechanism, and immediately upon startup place all data and memory.

In memory databasesare faster because they do not have to encode their data for the disk, not because they exist in memory as opposed to the disk.
New and interesting research is being made into databases that are kind of in between in memory and disk. As well as new forms of non-
 Volatile memory

#### transaction processing or analytics?

A transaction refers to a read or write that is performed on demand, rather than processed in batch.

the typical transaction pattern is known as online transaction processing, OLTP.

Analytics are atypical, it is not predictable how many records are needed, if they are being written or read, etc. This is known as online analytic processing, OLAP.

Vince comment - this is a spectrum more than a black and white thing.




