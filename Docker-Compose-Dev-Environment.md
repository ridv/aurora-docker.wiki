## Setting up the Scheduler development environment

### Setting up docker-compose

Follow the instructions on the [Docker website](https://docs.docker.com/compose/install/)

### Set up the compose file

Copy the docker-compose development yaml config file to the root of an Apache Aurora repository.

`$ wget https://raw.githubusercontent.com/ridv/aurora-docker/master/docker-compose/dev/docker-compose.yml`

### Compile the scheduler and generate installDist

`$ ./gradlew installDist`

### Bring up local cluster

* `$ docker-compose up -d` to bring the cluster in the background.
* `$ docker-compose up` to stream all logs to the console.

### Updating containers

When making changes to the scheduler, the changes should be compiled and the container running the scheduler should be restarted:

`$ ./gradlew installDist && docker restart aurora_aurora_1`

## Setting up the Aurora client

### Create Aurora client binary

`$ ./pants binary src/main/python/apache/aurora/kerberos:kaurora`

### Create a cluster.json

Place the following contents in a file located at `~/.aurora/clusters.json`

```json
[{
  "name": "devcluster",
  "scheduler_uri": "http://localhost:8081",
  "auth_mechanism": "UNAUTHENTICATED",
  "slave_run_directory": "latest",
  "slave_root": "/var/lib/mesos"
}]
```

### Alias aurora client for easier access

`$ alias aurora=$(pwd)/dist/kaurora.pex`

* Note, this alias will only be in effect for the current terminal on which the command is run.

### Try a hello world job
`$ aurora job create devcluster/www-data/prod/hello examples/jobs/hello_world.aurora`

Note that the thermos observer has not been integrated into this environment yet therefore sandbox links in the Aurora UI will not be resolvable.


## Endpoints

* Aurora Scheduler: http://localhost:8081
* Mesos Master: http://localhost:5050

