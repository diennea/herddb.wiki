# Build guide

Ensure you have at least JDK11 and Maven 3.6.X
```
$JAVA_HOME/bin/java -version
mvn -version
```

Clone from Github
```
git clone https://github.com/diennea/herddb/
git remote show origin
git branch
```

Checkout the branch you need to build (default to master)
```
git checkout -b release/0.11 origin/release/0.11
git branch
```

Perform maven clean install with the -DskipTests option
```
mvn clean install -DskipTests
```

You will find the build files under herddb-services/target/ (and inside the default maven repository .m2)