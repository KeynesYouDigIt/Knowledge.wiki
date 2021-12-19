Most indexes are B-trees for this sort of data https://github.com/KeynesYouDigIt/Knowledge/wiki/1.3-Storage-and-retrieval#b-trees

But many can be supported! https://www.postgresql.org/docs/13/indexes-types.html
> PostgreSQL provides several index types: B-tree, Hash, GiST, SP-GiST, GIN and BRIN. Each index type uses a different algorithm that is best suited to different types of queries. By default, the CREATE INDEX command creates B-tree indexes, which fit the most common situations.
- pg docs