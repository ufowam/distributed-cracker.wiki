## Zookeeper

The following nodes are tracked in zookeeper:

- /jobTrackerPrimary: ephemeral node to coordinate Primary/Backup election of the job trackers. It holds the connection parameters of the primary job tracker.
- /fileServerPrimary: ephemeral node to coordinate Primary/Backup election of the file servers. It holds the connection parameters of the primary file server.
- /jobs: 
  - /\<passwordHash\>: represents a job submitted to the infrastructure. Each node holds the status of the job (inprogress, found, fail).
      - /\<task\>: represents a task within a job. A password hash and a partition id define a task. Every task node holds the password hash and the partition id as data.
- /working: workers will place ephemeral nodes here to let other wokers know what tasks are being processed right now. This ensures that a task is only processed once.

## Client Driver

- Uses zookeeper to local the job tracker service
- Queries the job tracer service to create jobs and get status updates on existing jobs.
 
## Job Tracker Service

- Handles queries from client drivers 
- If it gets a query to create a job that already exists, it will return a success message to the client.
- When it receives a new job request, it:
  - Creates node for the job inside /jobs
  - Creates children tasks for each dictionary partition inside of the job node.

## File Server Service

- Handles dictionary partition queries from workers.

## Worker pool

- Uses zookeeper to locate the file server
- Watches /fileServerPrimary to get notified if the primary file server changes location.
- When a new worker is created, it will automatically start consuming tasks inside every job in the /jobs directory.  For each task it consumes, it will place an ephemeral node representing the task it is processing in /working to signal other workers that this task is already being processed. Once it is done processing a task, it delete both the task node in /jobs and the task node in /working.
- If a worker finds a password for a given hash , it will place the result inside of the respective /jobs/<hash> node. 
- After each task, if a worker didn’t find a password, it will check if there are any tasks inside of the respective /jobs/<hash> node. If that node doesn’t have any task children left, then the worker will set the job’s status to “not found” by updating the job node’s data.

## Failures/Scaling

- Primary job tracker and primary file server failure:  if a primary server fails, the backup server will be notified once zookeeper deletes the primary’s node. This will allow the backup node to take over as primary. 
- Dynamic worker addition/removal: since we do not keep any states in the workers, new workers can be added and removed without disrupting the system. 
  - If a new worker is added, it will just start consuming tasks inside of the /jobs node. 
  - If a worker fails or is removed while processing a job, the node it created in /working will disappear and another worker will be able to work on the task. 
