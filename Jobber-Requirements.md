## Job Data

Jobber must track the following data for each job:

1. Job ID (created by Jobber)
2. Job type (user-defined)
3. Job status (created, running, failed, succeeded, unknown)
4. Job owner (user who created the job)
5. Date/time created
6. Date/time last updated
7. Date/time completed
8. Tags associated with Job to facilitate user-defined search criteria

In addition, for each job, the user may add any number of textual messages indicating more detailed status of the job:

1. Message
2. Date/time the message was added to the Job

As a future enhancement, Jobber may also support a job hierarchy, where each Job could optionally consist of a set of child Jobs.

## Workflow

### Job Lifecycle

1. User creates job with job type (required) and tags (optional).  Initial status is 'created', created and last_updated timestamps are set upon creation.
2. User sets job status to 'running' when job starts. Last_updated time is modified.
3. As job progresses, user can add detailed status messages to job. Last_updated time is modified.
4. If job fails, user sets job status to 'failed'. Last_updated and completed times are modified.
5. If job succeeds, user sets job status to 'succeeded'. Last_updated and completed times are modified.
6. User can delete jobs on their schedule.

### Queries

Jobber currently supports the following queries for jobs:

1. Get job by job ID
2. Get "latest N" jobs
3. Get messages for job by job ID

In the future Jobber will support:

1. Get jobs by status
2. Get jobs by type
3. Get jobs by tag
4. and potentially, get job tree by job ID

## Project Status

Jobber is in an exploratory stage at this point.  Future work includes (but is not limited to):

* Support for additional queries (jobs by type, status, and tag)
* Application-managed bucketing (for tables that use buckets to limit partition sizes)
* Hierarchical job structure (i.e., child jobs)
* Authentication/Authorization (role-based access, multi-tenancy)
* Logging
* TLS/SSL
* Automated deployment (i.e., terraform/ansible)
* Improved build infrastructure, CICD
* Cassandra clustering
* Scale testing
* Official releases/upgrades
* Improved GoDeps support
