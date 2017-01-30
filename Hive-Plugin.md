Hive provides a [`RawStore`](https://github.com/apache/hive/blob/master/metastore/src/java/org/apache/hadoop/hive/metastore/RawStore.java) interface that serves as the interface to the Hive Metastore. There are two currently supported implementations of `RawStore`: [`ObjectStore`](https://github.com/apache/hive/blob/master/metastore/src/java/org/apache/hadoop/hive/metastore/ObjectStore.java) which provides an interface to traditional relational databases and [`HBaseStore`](https://github.com/apache/hive/blob/master/metastore/src/java/org/apache/hadoop/hive/metastore/hbase/HBaseStore.java) which facilitates using [HBase](http://hbase.apache.org) as the Hive Metastore.

We've extended the `RawStore` interface to provide a `GroundStore` interface that accepts requests from the Hive Server, converts into "Ground-speak" (nodes & edges), and sends requests to the Ground server. You can find the relevant code in `plugins/hive-plugin` in this repo.

#### Set up

- [Install Docker](https://docs.docker.com/docker-for-mac/)  
- Start neo4j (You might need to go to [neo4j](http://localhost:7474) and set your password to password)
```bash
docker run --detach --name neo --publish=7474:7474 \
--publish=7687:7687 --volume=$HOME/neo4j/data:/data neo4j
```  
  
- Start hive
```bash
docker run -it --link neo:neo --rm groundcontext/hive /bin/bash -c './bin/hive -hiveconf hive.root.logger=WARN,console'
```
