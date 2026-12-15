# A-dockerised-Nexuses-Registry-for-CICD-with-jenkins


A private Docker registry hosted on Sonatype Nexus Repository, run in a container and integrated with Jenkins. Jenkins builds Docker images and pushes them to the registry, and other hosts pull them from it.

## Architecture
























Started by user admin
Running as SYSTEM
Building in workspace /var/jenkins_home/workspace/java-maven-build
The recommended git tool is: NONE
using credential gitlab-credentials
 > git rev-parse --resolve-git-dir /var/jenkins_home/workspace/java-maven-build/.git # timeout=10
Fetching changes from the remote Git repository
 > git config remote.origin.url https://gitlab.com/twn-devops-bootcamp/latest/08-jenkins/java-maven-app.git # timeout=10
Fetching upstream changes from https://gitlab.com/twn-devops-bootcamp/latest/08-jenkins/java-maven-app.git
 > git --version # timeout=10
 > git --version # 'git version 2.47.3'
using GIT_ASKPASS to set credentials gitlab-credentials
 > git fetch --tags --force --progress -- https://gitlab.com/twn-devops-bootcamp/latest/08-jenkins/java-maven-app.git +refs/heads/*:refs/remotes/origin/* # timeout=10
 > git rev-parse refs/remotes/origin/jenkins-jobs^{commit} # timeout=10
Checking out Revision 7f6a47a6e11b34e2d79791148ecd252ec8de45ce (refs/remotes/origin/jenkins-jobs)
 > git config core.sparsecheckout # timeout=10
 > git checkout -f 7f6a47a6e11b34e2d79791148ecd252ec8de45ce # timeout=10
Commit message: "Merge branch 'feature/update-jenkins-jobs' into 'jenkins-jobs'"
 > git rev-list --no-walk 7f6a47a6e11b34e2d79791148ecd252ec8de45ce # timeout=10
[java-maven-build] $ /var/jenkins_home/tools/hudson.tasks.Maven_MavenInstallation/maven-3.9/bin/mvn --version
WARNING: A restricted method in java.lang.System has been called
WARNING: java.lang.System::load has been called by org.fusesource.jansi.internal.JansiLoader in an unnamed module (file:/var/jenkins_home/tools/hudson.tasks.Maven_MavenInstallation/maven-3.9/lib/jansi-2.4.0.jar)
WARNING: Use --enable-native-access=ALL-UNNAMED to avoid a warning for callers in this module
WARNING: Restricted methods will be blocked in a future release unless native access is enabled

Apache Maven 3.9.2 (c9616018c7a021c1c39be70fb2843d6f5f9b8a1c)
Maven home: /var/jenkins_home/tools/hudson.tasks.Maven_MavenInstallation/maven-3.9
Java version: 25.0.5.1, vendor: Eclipse Adoptium, runtime: /opt/java/openjdk
Default locale: en, platform encoding: UTF-8
OS name: "linux", version: "6.8.0-149-generic", arch: "amd64", family: "unix"
[java-maven-build] $ /var/jenkins_home/tools/hudson.tasks.Maven_MavenInstallation/maven-3.9/bin/mvn package
WARNING: A restricted method in java.lang.System has been called
WARNING: java.lang.System::load has been called by org.fusesource.jansi.internal.JansiLoader in an unnamed module (file:/var/jenkins_home/tools/hudson.tasks.Maven_MavenInstallation/maven-3.9/lib/jansi-2.4.0.jar)
WARNING: Use --enable-native-access=ALL-UNNAMED to avoid a warning for callers in this module
WARNING: Restricted methods will be blocked in a future release unless native access is enabled

WARNING: A terminally deprecated method in sun.misc.Unsafe has been called
WARNING: sun.misc.Unsafe::objectFieldOffset has been called by com.google.common.util.concurrent.AbstractFuture$UnsafeAtomicHelper (file:/var/jenkins_home/tools/hudson.tasks.Maven_MavenInstallation/maven-3.9/lib/guava-31.1-jre.jar)
WARNING: Please consider reporting this to the maintainers of class com.google.common.util.concurrent.AbstractFuture$UnsafeAtomicHelper
WARNING: sun.misc.Unsafe::objectFieldOffset will be removed in a future release
[INFO] Scanning for projects...
[INFO] 
[INFO] ---------------------< com.example:java-maven-app >---------------------
[INFO] Building java-maven-app 1.1.6
[INFO]   from pom.xml
[INFO] --------------------------------[ jar ]---------------------------------
[INFO] 
[INFO] --- resources:3.3.0:resources (default-resources) @ java-maven-app ---
[WARNING] Using platform encoding (UTF-8 actually) to copy filtered resources, i.e. build is platform dependent!
[INFO] skip non existing resourceDirectory /var/jenkins_home/workspace/java-maven-build/src/main/resources
[INFO] 
[INFO] --- compiler:3.15.0:compile (default-compile) @ java-maven-app ---
[INFO] Recompiling the module because of added or removed source files.
[WARNING] File encoding has not been set, using platform encoding UTF-8, i.e. build is platform dependent!
[INFO] Compiling 1 source file with javac [debug target 25] to target/classes
[INFO] 
[INFO] --- resources:3.3.0:testResources (default-testResources) @ java-maven-app ---
[WARNING] Using platform encoding (UTF-8 actually) to copy filtered resources, i.e. build is platform dependent!
[INFO] skip non existing resourceDirectory /var/jenkins_home/workspace/java-maven-build/src/test/resources
[INFO] 
[INFO] --- compiler:3.15.0:testCompile (default-testCompile) @ java-maven-app ---
[INFO] Recompiling the module because of changed dependency.
[WARNING] File encoding has not been set, using platform encoding UTF-8, i.e. build is platform dependent!
[INFO] Compiling 1 source file with javac [debug target 25] to target/test-classes
[INFO] 
[INFO] --- surefire:3.0.0:test (default-test) @ java-maven-app ---
[INFO] Using auto detected provider org.apache.maven.surefire.junitplatform.JUnitPlatformProvider
[INFO] 
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running AppTest
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.123 s - in AppTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 1, Failures: 0, Errors: 0, Skipped: 0
[INFO] 
[INFO] 
[INFO] --- jar:3.3.0:jar (default-jar) @ java-maven-app ---
[INFO] Building jar: /var/jenkins_home/workspace/java-maven-build/target/java-maven-app-1.1.6.jar
[INFO] 
[INFO] --- spring-boot:4.1.0:repackage (default) @ java-maven-app ---
[INFO] Replacing main artifact /var/jenkins_home/workspace/java-maven-build/target/java-maven-app-1.1.6.jar with repackaged archive, adding nested dependencies in BOOT-INF/.
[INFO] The original artifact has been renamed to /var/jenkins_home/workspace/java-maven-build/target/java-maven-app-1.1.6.jar.original
[INFO] ------------------------------------------------------------------------
[INFO] BUILD SUCCESS
[INFO] ------------------------------------------------------------------------
[INFO] Total time:  5.746 s
[INFO] Finished at: 2026-12-15T16:09:42Z
[INFO] ------------------------------------------------------------------------
[WARNING] 
[WARNING] Plugin validation issues were detected in 1 plugin(s)
[WARNING] 
[WARNING]  * org.apache.maven.plugins:maven-resources-plugin:3.3.0
[WARNING] 
[WARNING] For more or less details, use 'maven.plugin.validation' property with one of the values (case insensitive): [BRIEF, DEFAULT, VERBOSE]
[WARNING] 
[java-maven-build] $ /bin/sh -xe /tmp/jenkins1626411467505465536.sh
+ docker build -t 138.68.162.239:8083/java-maven-app:1.0 .
#0 building with "default" instance using docker driver

#1 [internal] load build definition from Dockerfile
#1 transferring dockerfile: 184B done
#1 DONE 0.0s

#2 [internal] load metadata for docker.io/library/amazoncorretto:25-alpine-jdk
#2 DONE 0.6s

#3 [internal] load .dockerignore
#3 transferring context: 2B done
#3 DONE 0.0s

#4 [1/3] FROM docker.io/library/amazoncorretto:25-alpine-jdk@sha256:1124f698f69d2185828dbd1a1ebeb9aee21884ac64bed7af3deeafd20b21a9dc
#4 resolve docker.io/library/amazoncorretto:25-alpine-jdk@sha256:1124f698f69d2185828dbd1a1ebeb9aee21884ac64bed7af3deeafd20b21a9dc 0.0s done
#4 DONE 0.0s

#5 [internal] load build context
#5 transferring context: 20.22MB 0.3s done
#5 DONE 0.3s

#4 [1/3] FROM docker.io/library/amazoncorretto:25-alpine-jdk@sha256:1124f698f69d2185828dbd1a1ebeb9aee21884ac64bed7af3deeafd20b21a9dc
#4 CACHED

#6 [2/3] COPY ./target/java-maven-app-*.jar /usr/app/
#6 DONE 0.2s

#7 [3/3] WORKDIR /usr/app
#7 DONE 0.1s

#8 exporting to image
#8 exporting layers
#8 exporting layers 1.7s done
#8 exporting manifest sha256:c486ecfb78e4d85044ddea23ad31b6c4b24ce29664dfb756a95c51bcb56517d2 0.0s done
#8 exporting config sha256:5e8eea4778e8c53b0288deb848a0550c2327d1389eaed7054294f23af3238e3a 0.0s done
#8 exporting attestation manifest sha256:42a7f4bc43d1296c71c20d02509506bfb7ea03d4b2f98d40c758d6e90c9d80ce
#8 exporting attestation manifest sha256:42a7f4bc43d1296c71c20d02509506bfb7ea03d4b2f98d40c758d6e90c9d80ce 0.1s done
#8 exporting manifest list sha256:60014f62348fb51fabf0d35331540dd8e30a71ae4933d87e7ae83846e7a93273 0.0s done
#8 naming to 138.68.162.239:8083/java-maven-app:1.0 done
#8 unpacking to 138.68.162.239:8083/java-maven-app:1.0
#8 unpacking to 138.68.162.239:8083/java-maven-app:1.0 0.3s done
#8 DONE 2.2s

 [33m1 warning found (use docker --debug to expand):
[0m - JSONArgsRecommended: JSON arguments recommended for CMD to prevent unintended behavior related to OS signals (line 8)
+ echo ****
+ docker login 138.68.162.239:8083 -u ed --password-stdin
Login Succeeded
+ docker push 138.68.162.239:8083/java-maven-app:1.0
The push refers to repository [138.68.162.239:8083/java-maven-app]
4f4fb700ef54: Waiting
881fc932939e: Waiting
66b634d0aade: Waiting
368716da65f9: Waiting
881fc932939e: Pushed
368716da65f9: Pushed
4f4fb700ef54: Pushed
66b634d0aade: Pushed
4700543510a6: Pushed
1.0: digest: sha256:60014f62348fb51fabf0d35331540dd8e30a71ae4933d87e7ae83846e7a93273 size: 856
Finished: SUCCESS













Project Description

This demo app shows a simple user profile app set up development and deployment using 
- index.html with pure js and css styles
- nodejs backend with express module
- mongodb for data storage
- Docker for containerization
- Amazon ECR as private repo
- MongoExpress as DB UI



All components are docker-based

### With Docker

#### To start the application

Step 1: Create docker network

    docker network create mongo-network 

Step 2: start mongodb 

    docker run -d -p 27017:27017 -e MONGO_INITDB_ROOT_USERNAME=admin -e MONGO_INITDB_ROOT_PASSWORD=password --name mongodb --net mongo-network mongo    

Step 3: start mongo-express
    
    docker run -d -p 8081:8081 -e ME_CONFIG_MONGODB_ADMINUSERNAME=admin -e ME_CONFIG_MONGODB_ADMINPASSWORD=password --net mongo-network --name mongo-express -e ME_CONFIG_MONGODB_SERVER=mongodb -e ME_CONFIG_MONGODB_URL=mongodb://mongodb:27017 mongo-express   

_NOTE: creating docker-network in optional. You can start both containers in a default network. In this case, just emit `--net` flag in `docker run` command_

Step 4: open mongo-express from browser

    http://localhost:8081

Step 5: create `user-account` _db_ and `users` _collection_ in mongo-express

<img width="1680" height="1050" alt="Screenshot 2026-09-05 at 13 23 54" src="https://github.com/user-attachments/assets/e5550e7b-9f02-49e6-8b77-df8a09319002" />


Step 6: Start your nodejs application locally - go to `app` directory of project 

    cd app
    npm install 
    node server.js

<img width="434" height="60" alt="started node app" src="https://github.com/user-attachments/assets/4ce6b929-db58-4424-a26f-4763e9cfa8ce" />


Step 7: Access you nodejs application UI from browser

    http://localhost:3000


<img width="1680" height="1050" alt="running app" src="https://github.com/user-attachments/assets/1d6d6e7d-5e4d-4cbe-9a75-fb587631f970" />

### With Docker Compose

#### To start the application

Step 1: start mongodb and mongo-express

    docker-compose -f docker-compose.yaml up
    
_You can access the mongo-express under localhost:8080 from your browser_
    
Step 2: in mongo-express UI - create a new database "user-account"

Step 3: in mongo-express UI - create a new collection "users" in the database "user-account"       
    
Step 4: start node server 

    cd app
    npm install
    node server.js
    
Step 5: access the nodejs application from browser 

    http://localhost:3000

#### To build a docker image from the application

    docker build -t my-app:1.0 .       
    
The dot "." at the end of the command denotes location of the Dockerfile.


step 7: Deploy Docker application on a server with Docker Compose


i. Copy Docker-compose file to remote server

ii. Login to private Docker registry on remote server to fetch our app image

iii. Start our application container with MongoDB and MongoExpress services using docker compose


Step 1:

Create an image of the application in the app folder and push it to the private registry:
Because the URL to access the mongo-db from the application is different when running the application in the same Docker network as the mongo-db (use mongodb://admin:password@mongodb instead of mongodb://admin:password@localhost:27017 or mongodb://admin:password@host.docker.internal:27017) we have to build a new version of the image (containing the adjusted server.js file) and push it to the private registry.

    cd app
    

Step 2: login to private registry
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 653455484040.dkr.ecr.us-east-1.amazonaws.com



Step 3:

a. build the image

    docker build -t my-app:1.0 .

b. tag the image
docker tag my-app:1.0 653455484040.dkr.ecr.us-east-1.amazonaws.com/my-app:1.1

c. push it to the registry
docker push 653455484040.dkr.ecr.us-east-1.amazonaws.com/my-app:1.1

<img width="1680" height="1050" alt="image versions in ecr" src="https://github.com/user-attachments/assets/2aa4a2d5-5375-4fa6-baf0-73e6cc2ab3df" />


Step 4: Copy the docker-compose.yaml file:

Switch to a server / directory where you want to run the application and copy the docker-compose.yaml file into this directory.

Step 6: Run the application
a. login to a private registry
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 653455484040.dkr.ecr.us-east-1.amazonaws.com

b. run docker-compose
docker-compose up -d


Test the application in the browser (http://localhost:3000, http://localhost:8081).


<img width="1680" height="1050" alt="running app" src="https://github.com/user-attachments/assets/cef4daf7-bff6-4201-a267-6d350cd1d3c8" />

