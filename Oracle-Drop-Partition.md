**# Oracle Drop Partition**

_ ALTER TABLE DROP PARTITION _
allows you to drop a partition and its data. 
If you would like to drop the partition but keep its data in the table, 
the Oracle partition must be merged into one of the adjacent partitions.

**Note:**  Far and away, the "drop partition" syntax is the fastest way to remove large volumes of data.  
By partitioning the data, dropping the whole partition takes mere seconds, as opposed to hours with traditional "delete" techniques.  Some AWR tools such as AWR use partitioned tables in order to remove stale performance data quickly and efficiently.

If an Oracle partition is dropped and a row is inserted that would have belonged to the Oracle dropped partition, 
the row will be stored in the next higher partition. If the highest Oracle partition is dropped, the insert will fail because the range of values represented by the Oracle dropped partition is no longer valid for the table.

The Oracle ALTER TABLE DROP PARTITION statement will also drop the corresponding Oracle partitions in each local index defined on  table. The Oracle index partitions are dropped even if they are marked as unusable.

If global indexes are defined on the table and the Oracle partition you want to drop is not empty, dropping the Oracle partition marks all the global, nonpartitioned indexes and all the partitions of global partitioned Oracle indexes as unusable.

_A table that contains only one Oracle partition cannot be dropped. You must drop the table._

The following example of the Oracle ALTER TABLE DROP PARTITION statement drops the Oracle partition jan12:

ALTER TABLE sales DROP PARTITION jan12;