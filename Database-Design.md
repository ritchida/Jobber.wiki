## Conceptual Design

Conceptually, the following Chen diagram depicts the Jobber entities and relationships:

![Jobber ERD](https://github.com/ritchida/Jobber/blob/master/docs/ChenDiagram.tiff)

Jobs have id, status, type, and tags attributes.  When a user creates a job, it is given an initial status and timestamp.  Users can then update the status and add messages to jobs, all of which are timestamped.  And a user can complete a job, which is also timestamped.  As a future enhancement, jobs may form a hierarchical tree with some jobs being composed of child jobs.

## Logical/Physical Design

Cassandra database table design is query-oriented.  The following queries (with a table associated with each) are currently supported by Jobber:

1. Get job by ID
2. Get latest N jobs
3. Get messages for job by job ID

Each of these tables must be modified on every insert, update, or delete of a row in the Jobber database.

Cassandra imposes a logical limit of 2,000,000,000 on the number of values a table can have. The number of values in a table is found by the following formula:
```
Num Values = numRows x (numCols - numPkeys - numStaticCols) + numStaticCols
```

In Cassandra version 2.1 and higher, the recommended maximum partition size is approximated as ~300 MB.  The partition size of a given table is approximated by the following formula:

```
Num Bytes = (partition keys) + (static columns) + numRows((cell keys) + (cell values)) + 8(numValues)
```

Each partition has 1 set of partition keys, and at most one set of static columns.  Each row has a cell key and values for each cell (non-key column).  Cell key size is approximated using the sizeof of the primary key (partition keys + clustering keys).  The 8(numValues) at the end of the formula corresponds to an 8-byte timestamp for each value.

NOTE: size of UUID = 16 bytes, size of timestamp = 8 bytes

### Query: Get Job by ID

The following table fulfills the query for get job by ID:

![](https://github.com/ritchida/Jobber/blob/master/docs/PhysicalJobByID.tiff)

#### number of values and rows

The job_id column constitutes the partition key for this table.  The ID is a timeuuid, which will uniquely identify each job, and facilitate ordering using the ID in other queries.  Thus, no other partition or clustering columns are needed in the primary key.  The remaining columns define the data that will be returned with a job when it is retrieved by its ID.

```
NumValues = numRows x (numCols - numPkeys - numStaticCols) + numStaticCols
NumValues = numRows x (8 - 1 - 0) + 0
NumValues = numRows x 7
```

Assuming 1 job per second on avg:
```
numRows/day = 60 x 60 x 24 = 86,400
numValues/day = 86,400 x 7 = 604,800
numValues/year = 220,752,000
numYears = 2,000,000,000 / 220,752,000   = 9.06
```

So this table gives us approximately 9 years of jobs without purging, which we will assume to be fine.

#### partition size

Assuming:
```
avg status size 10 chars
avg type size 50 chars
avg tag size 10 chars, 3 tags
avg owner size 10 chars
```

```
Partition size = (sizeof of partition keys) + (sizeof static columns) + numRows((sizeof cell keys) + (sizeof cell values)) + 8(numValues)
Partition size = (16) + (0) + numRows(16 + 3 timestamps + sizeof status + sizeof type + sizeof tags + sizeof owner) + 8(numValues)
(16)       + numRows(16 + 8 + 8 + 8 + 20 + 100 + 60 + 20) + 8(7 x 1 row)
Partition size = 16 + (1 row)(240) + 56
Partition size = 72 + 240
Partition size = = 312  
```

with the job_id as partition key, this gives one row per partition, which give roughly 312 bytes on avg per partition (very small partition)

### Query: Get Latest N Jobs

Problem: A single job per partition (as in jobs_by_id) forces cross-partition query across MANY partitions.  

Solution: Group together in buckets (of ? size) to facilitate querying from a single partition, and cluster by descending timeuuid to facilitate ordering in LIFO fashion. 

The following table fulfills the query for get latest N jobs:

![](https://github.com/ritchida/Jobber/blob/master/docs/PhysicalGetLatestNJobs.tiff)

The job_id column is used as a descending clustering column in the primary key of this table.  The partition key will be an integer bucket value, which is used merely to limit the size of a given partition.

#### number of values and rows

NumValues = numRows x (numCols - numPkeys - numStaticCols) + numStaticCols
NumValues = numRows x (9 - 2 - 0) + 0
NumValues = numRows x 7 

In other words, this table will contain the same number of values, and therefore the same number of rows as the jobs_by_id table.

#### partition size

Assuming the same sizes for status, type, tags, and owner:

```
Partition size = (sizeof of partition keys) + (sizeof static columns) + numRows((sizeof cell keys) + (sizeof cell values)) + 8(numValues)
Partition size = (4) + (0) + numRows(20 + sizeof 3 timestamps + sizeof status + sizeof type + sizeof tags + sizeof owner) + numRows(8)
Partition size = (16)       + numRows((20 + 8 + 8 + 8 + 20 + 100 + 60 + 20) + (8))
Partition size = 16 + numRows(244) + numRows(8)
Partition size = 16 + numRows(252)   
```

if numRows/day = 86,400
```
Partition size = 16 + 21,772,800 bytes/day
Partition size = 16 + 7,947,072,000 bytes/year
```

```
7,947,072,000 bytes / 300,000,000 bytes per partition = ~26.5 buckets per year
86,400 jobs per day * 365 = 31,536,000 jobs per year
31,536,000 jobs per year / 26.5 buckets per year = 1,190,038 jobs per bucket
```

<B>rounding to 1,000,000 jobs per bucket gives a partition size of 252,000,016 bytes (using ~32 buckets/year).</B>

CAVEAT: Still need to explore a legitimate scheme for application-managed bucketing.  Current implementation assumes bucket 0, this needs to be revised.

### Query: Get Messages for Job By ID

The following table fulfills the query for get job messages by job ID:

![](https://github.com/ritchida/Jobber/blob/master/docs/PhysicalJobMessagesByJobID.tiff)

The job_id column is used as the partition key in this table, with the created_timestamp (creation time of the message, not the job) is used as an ascending clustering column to order the messages by time of creation.  The remaining column contains an individual message's text.

#### number of values and rows

```
NumValues = numRows x (3 - 2 - 0) + 0
NumValues = numRows x 1 = numRows
```

At 1 job per second on avg
```
numRows/day = 60 x 60 x 24 = 86,400
numValues/day = 86,400
numValues/year = 31,536,000
numYears = 2,000,000,000 / 86,765 = 63.4
```

We should be good.

#### partition size

~3 MB reasonable partition physical size limit

assuming:
```
avg message size 50 chars
```

```
Partition size = (sizeof of partition keys) + (sizeof static columns) + numRows((sizeof cell keys) + (sizeof cell values)) + 8(numValues)
Partition size = (24) + (0) + numRows(24 + 100) + 8(numValues)
Partition size = (24)       + numRows(124) + 8(numRows)
Partition size = 24 + numRows(132)
```

Assuming the avg job has 10 messages, that would give:

```
24 + 1320 = 1344
```
with the job_id, message_created timestamp as partition key, 10 rows per partition on avg, which give roughly 1320 bytes on avg (very small partition)