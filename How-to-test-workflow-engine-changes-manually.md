:warning: Work-In-Progress :building_construction: 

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
  * `CAMUNDA_PLATFORM_VERSION` - set the environment variable if a different version is required
* Start Docker containers
  * Run the following `docker-compose` command in the project root directory
```
docker-compose -f docker-compose-core.yaml up -d
```
* Open the Operate Web-App http://localhost:8081/
  * Login with `demo/demo`
* Open the Tasklist Web-App http://localhost:8082
  * Login with `demo/demo`