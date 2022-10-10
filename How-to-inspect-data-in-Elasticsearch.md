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
  * Use a custom image tag to identify the image (e.g. `8.2.0-custom-version`)
```
docker build --build-arg DISTBALL='dist/target/camunda-zeebe*.tar.gz' -t camunda/zeebe:8.2.0-custom-version --target app .
```
* Check out the [camunda-platform](https://github.com/camunda/camunda-platform) project
* Add Kibana to `docker-compose-core.yaml`:
  ```yaml
  services:
    #..
    kibana:
      image: docker.elastic.co/kibana/kibana:${ELASTIC_VERSION:-7.17.0}
      container_name: kibana
      environment:
        - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
      ports:
        - 5601:5601
      limits:
        memlock:
          soft: -1
          hard: -1
      volumes:
        - kibana:/usr/share/kibana/data
      networks:
        - camunda-platform
      profiles:
        - dev
  
  volumes:
    #..
    kibana:
  ```
* Set the following environment variables
  * `CAMUNDA_PLATFORM_VERSION` - the version of the other platform components
```
export CAMUNDA_PLATFORM_VERSION=8.1.0
```
* Edit the Zeebe version in `docker-compose-core.yaml`:
```yaml
services:
  zeebe:
    # use our custom docker image for the zeebe service `8.2.0-custom-version`
    image: camunda/zeebe:${CAMUNDA_PLATFORM_VERSION:-8.2.0-custom-version}
```
* Start Docker containers
  * Run the following `docker-compose` command in the project root directory
  * Select the profile `dev` of `docker-compose.yaml` to start Kibana
```
docker-compose  --profile dev -f docker-compose-core.yaml up -d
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