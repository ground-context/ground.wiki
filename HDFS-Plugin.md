HDFS exposes traditional file system metadata. We are using the [Gobblin](https://github.com/linkedin/gobblin) tool from [LinkedIn](https://linkedin.com) to be alerted of new files and updates to files. We then extract metadata from within Gobblin and write it into a [Kafka](http://kafka.apache.org) topic. That metadata is read from Kafka and inserted into Ground.

We plan to integrate this service with the existing `KafkaResource` (in use by the Github integration described below) to allow integration with Aboveground services that might provide featurization or parsing services to extract new kinds of metadata from these files.

#### Set up

Start zookeeper container  
`docker run --detach --name zookeeper jplock/zookeeper:3.4.6`  
Start kafka container  
`docker run --detach --name kafka --link zookeeper:zookeeper ches/kafka`  
Create a topic "SampleTopic"
```bash
bash -c "clear && docker exec -it kafka bash"
unset JMX_PORT
bin/kafka-topics.sh --create \
  --topic SampleTopic \
  --partitions 1 \
  --replication-factor 1 \
  --if-not-exists \
  --zookeeper zookeeper:2181
```
Start schema registry container  
```bash
docker run --detach \
  --link zookeeper:zookeeper \
  --link kafka:kafka \
  --name=schema-registry \
  --hostname=schema-registry \
  -e SCHEMA_REGISTRY_KAFKASTORE_CONNECTION_URL=zookeeper:2181 \
  -e SCHEMA_REGISTRY_HOST_NAME=schema-registry \
  -e SCHEMA_REGISTRY_LISTENERS=http://localhost:8081 \
  confluentinc/cp-schema-registry:3.1.1
```
Start a hdfs container that has the plugin installed  
```bash
docker run --detach --rm \
  --name hdfs \
  --volume=$HOME/github/ground/plugins/ground-ingest:/tmp \
  --publish=9000:9000 \
  --link kafka:kafka \
  --link schema-registry:schema-registry \
  sequenceiq/hadoop-docker
```
Run the plugin script  
```bash
bash -c "clear && docker exec -it hdfs bash"
/tmp/target/ground-ingest-0.1-SNAPSHOT/bin/run_scheduler.sh
```

**TODO: create docker image with plugin installed and configured correctly, simplify commands**