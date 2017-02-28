### Prerequisites

If you are working on Ground Core, you will need the following systems installed and running in order to run the whole test suite.

1. Maven (version ≥ 3).
2. PostgreSQL (version ≥ 9.4). If you are on Mac OS X, we strongly recommend using [Postgres.app](https://postgresapp.com).
3. Cassandra (version ≥ 3.7). 
4. Neo4j (version ≥ 3.0.6). 

### Postgres set-up 

1. `createuser ground`
2. `createdb ground` 
3. In `ground-core/scripts/postgres`, run `python2.7 postgres_setup.py {username} {dbName}`. The server environment is set to use `ground/ground` (i.e., you would run `python2.7 postgres_setup.py ground ground`) but can be changed in `conf/config.yml`. The test environment is set to use `test/test` and can be changed in `ground-core/src/test/java/edu/berkeley/ground/api/PostgresTest.java`. 

**NOTE**: To run tests with the default configuration, you will need to run `createuser test` and `createdb test` as well.

### Cassandra set-up

1. `cqlsh -e "CREATE KEYSPACE ground with replication = { 'class' : 'SimpleStrategy', 'replication_factor' :1 };"`
2. In `ground-core/scripts/cassandra`, run `python2.7 cassandra_setup.py {keyspaceName}`. The server environment is set to use the `ground` keyspace but can be changed in `conf/config.yml`. The test environment is set to use the `test` keyspace and can be changed in `ground-core/src/test/java/edu/berkeley/ground/api/CassandraTest.java`.
3. To use the default test setup, make sure you create the test keyspace as well.

### Neo4j set-up

Neo4j shouldn't require any schema set up as it doesn't have predefined schemas. Neo4j's default credentials are `neo4j/neo4j`. I believe you have to go to `localhost:7474` and change the username and password by default. For a local test environment, the default configuration is `neo4j/password`, but you can change that in `ground-core/src/test/java/edu/berkeley/api/Neo4jTest.java`. 