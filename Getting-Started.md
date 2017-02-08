This page will guide you in getting ground (and it's plugins) running on docker. You can learn more about each plugin in the [wiki](https://github.com/ground-context/ground/wiki/Extending-Ground). 


* [Docker Images](https://hub.docker.com/u/groundcontext/)  
* [Dockerfiles](https://github.com/tarpdalton/ground-d)

You will first need to [install docker](https://docs.docker.com/docker-for-mac/) on your machine  

#Containers  
These are all the containers you will need to run ground and it's plugins. Run these docker commands in order.  
###Neo4J 
```bash
docker run --detach --name neo --publish=7474:7474 \
  --publish=7687:7687 --volume=$HOME/neo4j/data:/data neo4j
```

###Zookeeper
```bash
docker run --detach --name zookeeper jplock/zookeeper:3.4.6
```

###Kafka
```bash
docker run --detach --name kafka --link zookeeper:zookeeper ches/kafka
```

###Ground + Hive Plugin
```bash
docker run --detach --name ground --publish 8080:8080 \
  --link neo:neo --link kafka:kafka  groundcontext/hive \
  /bin/bash -c 'java -jar /tmp/jars/ground-core-0.1-SNAPSHOT.jar server /tmp/jars/config.yml'
```

###Git Plugin
```bash
docker run --detach \
  --link ground:ground \
  --link kafka:kafka \
  groundcontext/git /bin/ash -c "python parsegitlog.py"
```

###Schema Registry
```bash
docker run --detach --name schema-registry --publish 8082:8082 \
  --link zookeeper:zookeeper \
  --link kafka:kafka \
  --hostname=schema-registry \
  -e SCHEMA_REGISTRY_KAFKASTORE_CONNECTION_URL=zookeeper:2181 \
  -e SCHEMA_REGISTRY_HOST_NAME=schema-registry \
  -e SCHEMA_REGISTRY_LISTENERS=http://0.0.0.0:8082 \
  confluentinc/cp-schema-registry:3.1.1
```

###HDFS Plugin
```bash
docker run --detach \
  --name hdfs \
  --link kafka:kafka \
  --link schema-registry:schema-registry \
  --link ground:ground \
  groundcontext/hdfs
```

#Plugins

### API
You can access the API swagger ui at [http://localhost:8080/swagger](http://localhost:8080/swagger)

###Neo4j
To see data being loaded into ground go to the neo4j container's web ui at [http://localhost:7474/](http://localhost:7474/)    
Change the password to password if it prompts you.    
```bash 
# To see all data  
MATCH (n) RETURN n;   
# To delete all data  
match ()-[e]->() delete e;  
match (n) delete n;
```
###[Git Plugin](https://github.com/ground-context/ground/wiki/Github-Plugin)
Send a fake github webhook to ground by running a curl command. This will populate ground with a github repo's commit DAG.
```bash
curl -X POST \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
-d '{"repository": {"git_url": "git://github.com/ground-context/ground-context.github.io.git"}}' \
'http://localhost:8080/kafka?topic=github&key=ground-context.github.io'
```  
###[Hive Plugin](https://github.com/ground-context/ground/wiki/Hive-Plugin)
Login to the hive container and start the hive CLI. 
```bash
docker exec -it ground bash
# Start hive cli
hive -hiveconf hive.root.logger=WARN,console
```
Create a database
```sql
CREATE DATABASE GROUNDTEST;
```
###[HDFS Plugin](https://github.com/ground-context/ground/wiki/HDFS-Plugin)
Login to the hdfs container and run the gobblin pipeline
```bash
docker exec -it hdfs sh
./bin/run_scheduler.sh
```
It will pull metadata from the files stored in `hdfs://0.0.0.0:9000/user/root/input`. Stop the pipeline when it is done pulling the files and run
```bash
mv conf/jobConf/ground.pull conf/jobConf/zground.pull
./bin/run_scheduler.sh
```
This will load the data into ground  
###Kafka
If you want to look at the data in kafka run these commands  
```bash
docker exec -it kafka bash
# unset env variable
unset JMX_PORT
#list topics
bin/kafka-topics.sh --zookeeper zookeeper:2181 --list
# check topic's current config
bin/kafka-configs.sh --zookeeper zookeeper:2181 --describe --entity-type topics --entity-name github
# change topic retention time (simple way to clear topic)
bin/kafka-configs.sh --zookeeper zookeeper:2181 --alter --entity-type topics --entity-name github --add-config retention.ms=1000 
#consume a topic
bin/kafka-console-consumer.sh --bootstrap-server localhost:9092 --topic github --from-beginning
#write to a topic
bin/kafka-console-producer.sh --broker-list localhost:9092 --topic SampleTopic
```


## Getting Started Scenario

**TODO: EXPAND ON THIS** 

1. Setup Ground server.
2. Setup Kafka.
3. Setup github repo.
4. Setup Gobblin HDFS crawler.
6. Add provided scripts and commit and push to Github.
7. Add files to HDFS, wait till they're crawled (**how long does this take?**)
8. Run ETL script to load files into Hive. (**how do we generate lineage?**)
9. Run Hive query.
10. Run Ground query script.
11. Voilà data context.
