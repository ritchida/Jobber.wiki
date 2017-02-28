## REST API

### Resources

Jobber is a very simple service, supporting the following REST resources:

* Jobs
* Messages

#### Jobs

The Jobs resource currently supports the following URL paths:

```
v1/jobs
v1/jobs/{id}
v1/jobs?numLatest={n}
v1/jobs/{id}/messages
```
##### v1/jobs

###### GET
Issuing a GET on this path is not recommended, as it will result in a complete table scan in the Cassandra database.  However, it is currently supported as it is useful for testing purposes.

example:
```
curl  http://localhost:9090/v1/jobs
```

###### POST
Issuing a POST on this path results in creation of a new job.

examples:
```
curl -H "Content-Type: application/json" -X POST -d '{"Type": "Create EC2 Instance"}' http://localhost:9090/v1/jobs
curl -H "Content-Type: application/json" -X POST -d '{"Type": "Create EC2 Instance", "Tags": ["some","tags"]}' http://localhost:9090/v1/jobs
```

##### v1/jobs/{id}

###### GET
Issuing a GET on this path retrieves the job with the specified ID (note this does not currently include messages associated with the job).

example:
```
curl http://localhost:9090/v1/jobs/fab9a67a-fb7d-11e6-ac40-985aeb8b77e8 | jq
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   236  100   236    0     0   8928      0 --:--:-- --:--:-- --:--:--  9076
{
  "completed_at": "2017-02-25T17:15:18.087Z",
  "created_at": "2017-02-25T17:15:17.733Z",
  "id": "fab9a67a-fb7d-11e6-ac40-985aeb8b77e8",
  "owner": "danritchie",
  "status": "completed",
  "type": "integration test",
  "updated_at": "2017-02-25T17:15:18.087Z"
}
```

###### DELETE
Issuing a DELETE on this path results in deletion of the job with the specified ID.

example:
```
curl -H "Content-Type: application/json" -X DELETE http://localhost:9090/v1/jobs/fab9a67a-fb7d-11e6-ac40-985aeb8b77e8
```

##### v1/jobs?numLatest={n}

###### GET

Issuing a GET on this path results in retrieving the n latest jobs sorted in descending order of job creation.

example:
```
curl http://localhost:9090/v1/jobs?numLatest=2 | jq
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   497  100   497    0     0   8403      0 --:--:-- --:--:-- --:--:--  8283
[
  {
    "completed_at": "0001-01-01T00:00:00.000Z",
    "created_at": "2017-02-28T15:30:20.850Z",
    "id": "d0bae06d-fdca-11e6-b80d-985aeb8b77e8",
    "owner": "danritchie",
    "status": "queued",
    "tags": [
      "some",
      "tags"
    ],
    "type": "Create EC2 Instance",
    "updated_at": "2017-02-28T15:30:20.850Z"
  },
  {
    "completed_at": "0001-01-01T00:00:00.000Z",
    "created_at": "2017-02-28T15:29:25.302Z",
    "id": "af9eeb76-fdca-11e6-b80c-985aeb8b77e8",
    "owner": "danritchie",
    "status": "queued",
    "type": "Create EC2 Instance",
    "updated_at": "2017-02-28T15:29:25.302Z"
  }
]
```

#### Messages

The Messages resource is always associated with a specific job, and supports the following paths:

```
v1/jobs/{id}/messages
```

##### v1/jobs/{id}/messages

###### GET

Issuing a GET on this path retrieves all messages associated with the specified job, sorted in ascending order of message creation time.

example:
```
curl http://localhost:9090/v1/jobs/2338a630-fb9b-11e6-8204-985aeb8b77e8/messages | jq
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
100   249  100   249    0     0   4578      0 --:--:-- --:--:-- --:--:--  4611
[
  {
    "created_at": "2017-02-25T21:12:47.264Z",
    "message": "Adding first message to job"
  },
  {
    "created_at": "2017-02-25T21:13:29.479Z",
    "message": "Adding second message to job"
  },
  {
    "created_at": "2017-02-25T21:25:50.720Z",
    "message": "Adding third message to job"
  }
]
```

###### POST

Issuing a POST on this path results in adding the specified message to the job with the specified ID.

example:
```
curl -H "Content-Type: application/json" -X POST -d '"Adding first message to job"' http://localhost:9090/v1/jobs/2338a630-fb9b-11e6-8204-985aeb8b77e8/messages
```