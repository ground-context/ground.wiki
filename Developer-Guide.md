# Docker images
[This repo](https://github.com/tarpdalton/ground-d) has the Dockerfiles  
***TODO: Move into ground project or org***
### Hive Plugin Image
```bash
```
### Github Plugin Image
```bash
```
### HDFS Plugin Image
```bash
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
