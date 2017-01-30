# Docker images
[This repo](https://github.com/tarpdalton/ground-d) has the Dockerfiles  
***TODO: Move dockerfiles into ground project or ground org***
### Hive Plugin Image
```bash
# Build image 
cd ground-d
cp ../ground/ground-core/target/ground-core-0.1-SNAPSHOT.jar hive/
cp ../ground/plugins/hive-plugin/target/ground-hive-plugin-0.1-SNAPSHOT.jar hive/
cd hive
docker build --tag groundcontext/hive
# Tag image
docker tag groundcontext/hive groundcontext/hive:<commitHash>
# Push image
docker push groundcontext/hive:<commitHash>
docker push groundcontext/hive
```
### Github Plugin Image
```bash
# Build image
cd ground-d
cp ../ground/plugins/github-plugin/* git
cd git
docker build --tag groundcontext/git .
# Tag image
docker tag groundcontext/git groundcontext/git:<commitHash>
# Push image
docker push groundcontext/git:<commitHash>
docker push groundcontext/git
```
### HDFS Plugin Image
```bash
# Build image
cd ground-d
unzip ../ground/plugins/ground-ingest/target/ground-ingest-plugin-0.1-SNAPSHOT-bin.zip -d hdfs/
cd hdfs
docker build --tag groundcontext/hdfs .
# Tag image
docker tag groundcontext/hdfs groundcontext/hdfs:<commitHash>
# Push image
docker push groundcontext/hdfs:<commitHash>
docker push groundcontext/hdfs
```

### Plain Ground Image
```bash
# Create image
cd /Users/gfz081/github/ground/ground-core
mvn clean package docker:build -DskipTests
# Tag image
docker tag <imageID> groundcontext/ground
docker tag groundcontext/ground groundcontext/ground:<commitHash>
# Push image
docker push groundcontext/ground
docker push groundcontext/ground:<commitHash>
```

# Generating/Updating the swagger docs
```bash
mvn clean package -DskipTests
java -jar ground-core/target/ground-core-0.1-SNAPSHOT.jar server ground-core/conf/config.yml    
cd docs/api/
wget -N http://localhost:8080/swagger.json
```
