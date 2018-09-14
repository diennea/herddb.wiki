# Release guide

Set up and cache Github credentials:
`git push --dry-run`

Ensure you have at least JDK10
`$JAVA_HOME/bin/java --version`

## Cut release branch

- start a the release branch, say you are releasing 0.7.0
- current master should be 0.7.0-SNAPSHOT, new master will be 0.8.0-SNAPSHOT

```
BRANCH_NAME=release/0.7
RELEASE_DEVELOPMENT_VERSION=0.7.1-SNAPSHOT
RELEASE_VERSION=0.7.0
MASTER_DEVELOPMENT_VERSION=0.8.0-SNAPSHOT
TAG=v$RELEASE_VERSION
JAVA_HOME=/usr/java/current10


git checkout master
git pull --rebase
mvn release:clean
mvn release:branch -DbranchName=$BRANCH_NAME -DdevelopmentVersion=$MASTER_DEVELOPMENT_VERSION
```

From now you can expect:
- on master pom.xml version is MASTER_DEVELOPMENT_VERSION
- you have a release branch named BRANCH_NAME
- in BRANCH_NAME pom.xml version is RELEASE_DEVELOPMENT_VERSION


## Perform release on the branch

```
git checkout $BRANCH_NAME
mvn release:prepare -DautoVersionSubmodules=true  -DreleaseVersion=$RELEASE_VERSION -Dtag=$TAG  -DdevelopmentVersion=$RELEASE_DEVELOPMENT_VERSION -Darguments='-DskipTests=true' 
```

From now you can expect:
- in BRANCH_NAME pom.xml version is RELEASE_DEVELOPMENT_VERSION
- you have a new tag named TAG
- in TAG version.xml is RELEASE_VERSION


## Deploy artifacts to Maven Central

```
git checkout $TAG
mvn release:perform -DreleaseProfiles=ossrh -Darguments='-DskipTests=true' 
```