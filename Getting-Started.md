# Getting Started with Ground

Ground provides a simple set of interactions via a REST API. You can find the full API documentation [here](http://www.ground-context.org/docs). To help familiarize new users with Ground, we've developed integrations with a few of the most common tools that generate consumable metadata. In particular, we've built integrations with [Hive](http://hive.apache.org), [HDFS](http://hadoop.apache.org/), and [Github](https://github.com). We are capturing file system metadata from HDFS, relational catalog metadata from Hive, and commit history metadata from git / GitHub.

## Services

### Hive

#### Background

Hive provides a [`RawStore`](https://github.com/apache/hive/blob/master/metastore/src/java/org/apache/hadoop/hive/metastore/RawStore.java) interface that serves as the interface to the Hive Metastore. There are two currently supported implementations of `RawStore`: [`ObjectStore`](https://github.com/apache/hive/blob/master/metastore/src/java/org/apache/hadoop/hive/metastore/ObjectStore.java) which provides an interface to traditional relational databases and [`HBaseStore`](https://github.com/apache/hive/blob/master/metastore/src/java/org/apache/hadoop/hive/metastore/hbase/HBaseStore.java) which facilitates using [HBase](http://hbase.apache.org) as the Hive Metastore.

We've extended the `RawStore` interface to provide a `GroundStore` interface that accepts requests from the Hive Server, converts into "Ground-speak" (nodes & edges), and sends requests to the Ground server. You can find the relevant code in `plugins/hive-plugin` in this repo.

#### Set up

**TODO: INSERT SETUP INSTRUCTIONS. DOCKER?**

### HDFS

#### Background

HDFS exposes traditional file system metadata. We are using the [Gobblin](https://github.com/linkedin/gobblin) tool from [LinkedIn](https://linkedin.com) to be alerted of new files and updates to files. We then extract metadata from within Gobblin and write it into a [Kafka](http://kafka.apache.org) topic. That metadata is read from Kafka and inserted into Ground.

We plan to integrate this service with the existing `KafkaResource` (in use by the Github integration described below) to allow integration with Aboveground services that might provide featurization or parsing services to extract new kinds of metadata from these files.

#### Set up

**TODO: INSERT SETUP INSTRUCTIONS. DOCKER?**

### Github & git

#### Background

Github provides a [Webhooks API](https://developer.github.com/v3/repos/hooks/) that alerts subscribing services to new events. Ground's `KafkaResource` listens for these events and notifies a registered service. The registered service is a simple Python server that, on update, clones the repository, extracts the new commits that have been pushed since the last commit, and updates a Ground object with the new commits.

This allows us to track commits as they are made, and we can use this information to associate git commits with other events that happen within the scope of Ground (e.g., an ETL event that loads HDFS files into Hive).

#### Set up

**TODO: INSERT SETUP INSTRUCTIONS. DOCKER?**

## Getting Started Scenario

** TODO: EXPAND ON THIS ** 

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