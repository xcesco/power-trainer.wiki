# Setup JHipster
This notes are about how I created this project using JHIpster. The starting point is this link about jhipster [installation](https://www.jhipster.tech/installation/).

Go to `~/git/power-trainer` and I configured jhipster via docker with the following commands:

To pull the latest JHipster Docker image:
```
docker image pull jhipster/jhipster:v7.0.0-beta.1
```

To execute a container with the pulled image and to used it for this project

```
docker container run --name jhipster-power-trainer -v ${PWD}:/home/jhipster/app -v ~/.m2:/home/jhipster/.m2 -p 8080:8080 -p 9000:9000 -p 3001:3001 -d -t jhipster/jhipster:v7.0.0-beta.1
```

To enter in the shell of created container `docker container exec -it jhipster-power-trainer bash`

In the container shell just execute `jhipster` to create the project.

## Common operations
To check that your container is running, use the command `docker container ps`.

To stop the container run: `docker container stop jhipster-power-trainer`
And to start again, run: `docker container start jhipster-power-trainer`

In case you update the Docker image (rebuild or pull from the Docker hub), it’s better to remove the existing container, and run the container all over again. To do so, first stop the container, remove it and then run it again:
```
docker container stop jhipster-power-trainer
docker container rm jhipster-power-trainer
docker image pull jhipster/jhipster
docker container run --name jhipster-power-trainer -v ~/jhipster:/home/jhipster/app -v ~/.m2:/home/jhipster/.m2 -p 8080:8080 -p 9000:9000 -p 3001:3001 -d -t jhipster/jhipster
```