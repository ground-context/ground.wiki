Github provides a [Webhooks API](https://developer.github.com/v3/repos/hooks/) that alerts subscribing services to new events. Ground's `KafkaResource` listens for these events and notifies a registered service. The registered service is a simple Python server that, on update, clones the repository, extracts the new commits that have been pushed since the last commit, and updates a Ground object with the new commits.

This allows us to track commits as they are made, and we can use this information to associate git commits with other events that happen within the scope of Ground (e.g., an ETL event that loads HDFS files into Hive).

#### Set up

- [Install Docker](https://docs.docker.com/docker-for-mac/)  
- Start neo4j (You might need to go to [neo4j](http://localhost:7474) and set your password to password)
```bash
docker run --detach --name neo --publish=7474:7474 \
--publish=7687:7687 --volume=$HOME/neo4j/data:/data neo4j
```  
  
- Start Zookeeper  
```bash
docker run --detach --name zookeeper jplock/zookeeper:3.4.6
```
- Start Kafka  
```bash
docker run --detach --name kafka --link zookeeper:zookeeper ches/kafka
```
- Start [Ground](https://hub.docker.com/r/groundcontext/ground/)  
```bash
docker run --detach --name ground --publish=8080:8080 \
--link neo:neo --link kafka:kafka groundcontext/ground
```
- Start git parsing container
```bash
docker run -it --rm \
--link ground:ground \
--link kafka:kafka \
groundcontext/git /bin/ash -c "python parsegitlog.py"
```   

- Use the ground [kafka API](http://www.ground-context.org/ground/api/#!/kafka/sendKafkaMessage) to emulate a github webhook from a repo  
```bash 
curl -X POST \
--header 'Content-Type: application/json' \
--header 'Accept: application/json' \
-d '{"repository": {"git_url": "git://github.com/ground-context/ground.git"}}' \
'http://localhost:8080/kafka?topic=github&key=ground'
```  
- You can watch the kafka topic
```bash
docker run --rm \
--link zookeeper:zookeeper \
ches/kafka \
kafka-console-consumer.sh --topic github --from-beginning --zookeeper zookeeper:2181
```
- Check [neo4j](http://localhost:7474) for the commits  
```java
MATCH (n)
RETURN n;
```
