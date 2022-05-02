Zeebe has an official exporter for Elasticsearch (ES). It exports data to ES based on the exporter configuration.

The inspection of this data in ES can be useful for manual testing of new or updated ES index templates. The inspection is based on [Kibana](https://www.elastic.co/).

# Step-By-Step Guide 

* Build Zeebe 
  * Run the following Maven command in the project root directory 
```
mvn clean install -DskipTests
```
* Build a Docker image
  * Run the following Docker build command in the project root directory  
  * Use a custom image tag to identify the image (e.g. `1.4.0-dmn`)
```
docker build --build-arg DISTBALL=dist/target/camunda-cloud-zeebe*.tar.gz -t camunda/zeebe:1.4.0-dmn --target app .
```
* Check out the [camunda-cloud-get-started](https://github.com/camunda-cloud/camunda-cloud-get-started) project
* Set the following environment variables
  * `CAMUNDA_CLOUD_VERSION` - the custom image tag that was used for the Docker image
```
export CAMUNDA_CLOUD_VERSION=1.4.0-dmn
```
* Start Docker containers
  * Run the following `docker-compose` command in the project root directory
  * Select the profile `dev` of `docker-compose.yaml` to start Kibana
```
docker-compose --profile dev up -d
```
* Open the Kibana Web-App http://localhost:5601
* In Kibana, configure the index patterns
  * Go to `Management > Stack Management > Kibana > Index Patters`
  * Create a new index pattern for `zeebe-record-*`
  * If you don't see any indexes then make sure to export some data first (e.g. deploy a process). The indexes of the records are created when the first record of this type is exported. 
* In Kibana, inspect the data
  * Go to `Analytics > Discover` 
  * Select the index pattern 
  * Now, you should see some data
  * If you don't see any data then you should check the time selector
  * Check also the filter to limit the data  

:warning: Keep in mind to wipe the ES data before updating the ES index patterns of Zeebe (i.e. or before switching to a new Zeebe version).