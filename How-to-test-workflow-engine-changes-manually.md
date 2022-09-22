If you implement an enhancement for the workflow engine or fix a bug then it is recommended to test the changes manually. 

This guide shows you how to test the changes locally using Operate. 

# Step-By-Step Guide 

* Build Zeebe 
  * Run the following Maven command in the project root directory 
```
mvn clean install -DskipTests -DskipChecks
```
* Build a Docker image
  * Run the following Docker build command in the project root directory  
  * Use a custom image tag to identify the image (e.g. `8.1.0-issue-9185`)
```
docker build --build-arg DISTBALL=dist/target/camunda-zeebe*.tar.gz -t camunda/zeebe:8.1.0-issue-9185 --target app .
```
* Check out the [camunda-platform](https://github.com/camunda/camunda-platform) project
* Change the version of the Zeebe image to the custom image tag that was used for the Docker image
  * `CAMUNDA_PLATFORM_VERSION` - set the environment variable if a different version is required (e.g. `8.1.0-issue-9185`)
  * Or, change the version in the `docker-compose` file manually
* Start Docker containers
  * Run the following `docker-compose` command in the project root directory
```
docker-compose -f docker-compose-core.yaml up -d
```
* Open the Operate Web-App http://localhost:8081/
  * Login with `demo/demo`
* Open the Tasklist Web-App http://localhost:8082
  * Login with `demo/demo`

# Troubleshooting

## Incompatible version between Zeebe and Operate/Tasklist

It can happen that the default version of Operate/Tasklist is incompatible with your local build Zeebe version.

__How to detect?__ Check the Operate/Tasklist logs (e.g. `docker logs operate`), for `Import is not possible for Zeebe version`
> 2022-07-04 14:58:34.496 ERROR 7 --- [import_2] i.c.o.z.ImportJob : Import is not possible for Zeebe version: 8.1

__How to solve?__ Switch the docker image to a newer [Operate release](https://github.com/camunda/operate/tags)/[Tasklist release](https://github.com/camunda/tasklist/tags); or switch to their `SNAPSHOT` images:
- `camunda/operate:SNAPSHOT`
- `camunda/tasklist:SNAPSHOT`