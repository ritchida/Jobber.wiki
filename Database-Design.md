## Conceptual Design

Conceptually, the following Chen diagram depicts the Jobber entities and relationships:

![Jobber ERD](https://github.com/ritchida/Jobber/blob/master/docs/ChenDiagram.tiff)

Jobs have id, status, type, and tags attributes.  When a user creates a job, it is given an initial status and timestamp.  Users can then update the status and add messages to jobs, all of which are timestamped.  And a user can complete a job, which is also timestamped.  As a future enhancement, jobs may form a hierarchical tree with some jobs being composed of child jobs.

## Logical/Physical Design

Cassandra database table design is query-oriented.  The following queries are currently supported by Jobber:

1. Get job by ID
2. Get latest N jobs
3. Get messages for job by job ID

Cassandra imposes a logical limit of 2,000,000,000 on the number of values a table can have. The number of values in a table is found by the following formula:
```
Num Values = numRows x (numCols - numPkeys - numStaticCols) + numStaticCols
```

In Cassandra version 2.1 and higher, the recommended maximum partition size is ~300 MB.  The partition size of a given table is approximated by the following formula:

```
Num Bytes = (sizeof of partition keys) + (sizeof static columns) + numRows((sizeof cell keys) + (sizeof cell values)) + 8(numValues)
```


### Query: Get Job by ID

The following logical table fulfills the query for get job by ID:

![](https://github.com/ritchida/Jobber/blob/master/docs/PhysicalJobByID.tiff)

The job_id column constitutes the partition key for this table.  The ID is a timeuuid, which will uniquely identify each job, and facilitate ordering using the ID in other queries.  Thus, no other partition or clustering columns are needed in the primary key.  The remaining columns define the data that will be returned with a job when it is retrieved by its ID.

### Query: Get Latest N Jobs

The following logical table fulfills the query for get latest N jobs:

![](https://github.com/ritchida/Jobber/blob/master/docs/PhysicalGetLatestNJobs.tiff)

The job_id column is used as a descending clustering column in the primary key of this table.  The partition key will be an integer bucket value, which is used merely to limit the size of a given partition.

### Query: Get Messages for Job By ID

The following logical table fulfills the query for get job messages by job ID:

![](https://github.com/ritchida/Jobber/blob/master/docs/PhysicalJobMessagesByJobID.tiff)

The job_id column is used as the partition key in this table, with the created_timestamp (creation time of the message, not the job) is used as an ascending clustering column to order the messages by time of creation.  The remaining column contains an individual message's text.