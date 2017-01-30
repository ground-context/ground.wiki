**NOTE**: If you haven't yet done the [[Getting Started tutorial|Getting-Started]], we strongly recommend that you do that before you start trying to adapt Ground to fit your own use cases.

Dealing with Ground's concept of versioned Nodes and Edges can understandably require some mental hoop-jumping that we believe is not necessary. We believe that data context will be the most effective when users can instead stay in the context of whatever logical objects they are thinking about. In that vein, we are beginning to build a library of translation scripts. The aim of these scripts is to provide interfaces that more closely resemble the kinds of metadata being scored (e.g., relational metadata or file system metadata). You can find our existing wrapper libraries [here](). **TODO: Figure out how to organize the organization!**

We recommend using these scripts both as starting points for your own use cases as well as templates to follow for developing your own. 

If you do write such a script and would like to share back with the community, we'd be very excited to have any contributions you'd like to make!





Ground provides a simple set of interactions via a REST API. You can find the full API documentation [here](http://www.ground-context.org/ground/api/). To help familiarize new users with Ground, we've developed integrations with a few of the most common tools that generate consumable metadata. In particular, we've built integrations with [Hive](http://hive.apache.org), [HDFS](http://hadoop.apache.org/), and [Github](https://github.com). We are capturing file system metadata from HDFS, relational catalog metadata from Hive, and commit history metadata from git / GitHub.