Nexus-Docker-Registry-CICD: A Dockerised Nexus Private Registry for Jenkins CI/CD Pipelines


A Dockerised Sonatype Nexus private registry integrated with Jenkins to build, store and deploy container images through an automated CI/CD pipeline.




## Architecture


<img width="2048" height="1152" alt="architectural diagram" src="https://github.com/user-attachments/assets/9709327d-595e-490f-83fd-817f4df70eb9" />



## Project Description




A private Docker registry hosted on Sonatype Nexus Repository, run in a container and integrated with Jenkins. Jenkins builds Docker images and pushes them to the registry, and other hosts pull them from it for deployment using 
- Java as a programming language
- Apache Maven to build the JAR artifact
- Docker for containerization
- Nexus for artifact repository management
- Gitlab for version control and source code management
- Jenkins as a build and test automation tool





## Prerequisites

- Two (2) Linux Ubuntu instances with Docker installed eg. an ubuntu droplet
- Open ports: `8080` (Jenkins UI) and `22` (SSH client)  - Jenkins-server 
- Open ports: `8081` (Nexus UI), `22` (SSH client) and `8083` (Docker registry) - nexus-server
- Ensure private key has only read only permission for primary user
- At least 4 GB RAM on each server for Nexus sonatype work files and jenkins jobs  

## 1. Run Nexus in Docker

```bash
docker volume create nexus-data

docker run -d \
  --name nexus \
  --restart unless-stopped \
  -p 8081:8081 \
  -p 8083:8083 \
  -v nexus-data:/nexus-data \
  sonatype/nexus3
```

Get the initial admin password:

```bash
docker exec -it nexus /bin/sh
cat /nexus-data/admin.password
```

Open `http://<SERVER_IP>:8081`, sign in as `admin` and complete the setup wizard.

## 2. Create the Docker Registry

1. Go to **Settings (gear) → Repository → Repositories → Create repository**.
2. Choose **docker (hosted)**.
3. Set the name, for example `docker-hosted`.
4. Under **Repository Connectors**, enable **HTTP** and set the port to `8083`.
5. Save.


<img width="1680" height="1050" alt="Docker Hosted Registry Configuration" src="https://github.com/user-attachments/assets/073d70af-7f5f-45c6-adba-5f09c5f3b8b6" />




## 3. Enable the Docker Bearer Token Realm

1. Go to **Security → Realms**.
2. Move **Docker Bearer Token Realm** to the **Active** list.
3.  Save.

If login still returns `401 Unauthorized`, move the realm higher in the Active list.

<img width="1680" height="1050" alt="Docker Bearer Token Realm Configured" src="https://github.com/user-attachments/assets/91232a54-56ff-4f8c-b7a9-dcf7da2ec443" />


## 4. Create a CI user

1. Go to **Security → Roles** and create a role with the privileges `nx-repository-view-docker-*-*`.

<img width="1680" height="1050" alt="nx-role-configuration with view* priviledges" src="https://github.com/user-attachments/assets/4b7b7377-0247-4e27-9d66-ea8125135d0e" />



<img width="1680" height="1050" alt="nx-role-configured" src="https://github.com/user-attachments/assets/a5f12efc-3d2c-4caf-8f76-1662d2ab8bc6" />



2. Go to **Security → Users** and create a user, for example `ed`, with that role.

<img width="1680" height="1050" alt="nx-usr-account-configured" src="https://github.com/user-attachments/assets/f1f6971b-cbfb-4ef2-8a81-b0eb74c691b0" />




For production, put Nexus behind a reverse proxy with TLS instead.



## 5. Configure Jenkins

a. Run Jenkins in Docker

```bash
docker run -d \
  --name jenkins \
  --restart unless-stopped \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  jenkins/jenkins:lts-jdk25
```


<img width="1339" height="219" alt="dockerise jenkins" src="https://github.com/user-attachments/assets/13592fe6-1669-4798-bb1b-628d5ff75ceb" />


b. Get the initial admin password:

```bash
docker jenkins exec -it bash
cat /var/jenkins_home/secrets/initialAdminpassword
```

c. Open `http://<SERVER_IP>:8081`, sign in as `admin` and complete the setup wizard.

d.  Go to **Settings → Credentials** and add a **Username with password** credential for  source code management platform such as gitlab or github and repeat the same step to add CI or Nexus and docker client credentials

e. d.  Go to **Settings → Tools** and complete the **Maven Automatic Installation with the name maven-3.9 and version 3.9.2** 


<img width="1680" height="1050" alt="mvn build tool installation on jenkins" src="https://github.com/user-attachments/assets/4567f3c5-680c-42c0-864f-eb2c2bf4f9aa" />

f. Go to **Manage Jenkins → Create New Freestyle Job** Under ****source code management****, copy and past the url https://github.com/eedontoh/Nexus-Docker-Registry-CICD-A-Dockerised-Nexus-Private-Registry-for-Jenkins-CI-CD-Pipelines.git to clone the java app. **select your github credentials and set branch to jenkins-jobs**. 

<img width="1680" height="1050" alt="Source code mgt config" src="https://github.com/user-attachments/assets/76c3a1f5-f954-4c60-922f-bcfee61e8060" />


g. Under **Build Environment**, enable **Use secret text(s) or file(s)**. Add a *Username and password (separated)* binding with the variables `NEXUS_USER` and `NEXUS_PASS`, using `nexus-creds`. 

<img width="1680" height="1050" alt="environmental variables config" src="https://github.com/user-attachments/assets/486baa09-e668-4ab3-892e-e7a683295ad8" />

h. Then add a **Invoke Top-level Maven Targets** **under build step**, choose `maven 3.9` and set  `--version` as goal. Repeat the last step with `packgae` as goal, then save changes and **Execute Build Now**
   
<img width="1680" height="1050" alt="build steps configs" src="https://github.com/user-attachments/assets/de03f2b9-76b6-4999-a1f6-88642447f382" />


## 7. Configure Docker Commands to be available in jenkins

a. A new name named volume is required to make docker commands available in jenkins, so we delete the existing container, create a new a one and attach the existing data in jenkins_home to the new container and the new volume docker.sock 

```bash
docker stop <jenkins-container-image-ID>

docker rm <jenkins-container-image-ID>

```

b. 

```bash
docker run -d \
  --name jenkins \
  --restart unless-stopped \
  -p 8080:8080 \
  -p 50000:50000 \
  -v jenkins_home:/var/jenkins_home \
  -v /var/run/docker.sock:/var/run/docker.sock \
  jenkins/jenkins:lts-jdk25
```



c. repeat steps 6 b to h


d. enter the new jenkins and set read-write permissions on docker.sock
```bash
docker jenkins exec -u 0 -it bash
chmod 666 /var/run/docker.sock
```


<img width="831" height="292" alt="set permissions on docker sock" src="https://github.com/user-attachments/assets/2d986dbf-c5bd-4da1-9452-afa1d333a1f3" />

e. set up docker commands in jenkins

```bash
docker jenkins exec -u 0 -it bash
curl https://get.docker.com > dockerinstall && chmod 777 dockerinstall && ./dockerinstall
```


<img width="831" height="877" alt="set docker commands in jenkins" src="https://github.com/user-attachments/assets/14f14648-8213-45d8-93f4-d32246f4571b" />




## 8. Configure the Docker daemon (HTTP registry)


The registry uses plain HTTP, so mark it as insecure on every host that pushes or pulls:

`exit
vim /etc/docker/daemon.json`
```json
{
  "insecure-registries": ["<SERVER_IP>:8083"]
}
esc
:wq!
```

```bash
sudo systemctl restart docker
```


<img width="831" height="302" alt="configure docker daemon" src="https://github.com/user-attachments/assets/c1d22eea-9c5a-4412-8d7e-cc03a604723f" />







## 7. Restart stopped docker container, Reconfigure permissions on docker.sock file and Repeat Freestyle job configuration from previous steps


<img width="1593" height="175" alt="daemon json vim" src="https://github.com/user-attachments/assets/181006f5-24e7-429a-b7fc-66da3de179a5" />


Under **Build Environment**, enable **Use secret text(s) or file(s)**. Add a *Username and password (separated)* binding with the variables `NEXUS_USER` and `NEXUS_PASS`, using `nexus-creds`. 


<img width="1680" height="1050" alt="build steps configs" src="https://github.com/user-attachments/assets/d742f439-c75a-4bea-9dc9-8d36601c68c9" />


Then add an **Execute shell** step:

```bash
echo "$NEXUS_PASS" | docker login -u "$NEXUS_USER" --password-stdin <SERVER_IP>:8083

docker build -t <SERVER_IP>:8083/myapp:${BUILD_NUMBER} .
```


```
docker push <SERVER_IP>:8083/myapp:${BUILD_NUMBER}
```


```
docker logout <SERVER_IP>:8083
```

<img width="1680" height="1050" alt="Docker image of java app successfully built and pushed by jenkins" src="https://github.com/user-attachments/assets/fc6460f7-6462-4c48-8188-f855804d8c23" />




## 8. Pull an image

```bash
docker pull <SERVER_IP>:8083/myapp:<tag>
```




<img width="1680" height="1050" alt="Published on app on Nexus Docker Hosted Registry" src="https://github.com/user-attachments/assets/7896638e-efb8-4aff-a71b-0f82f73d7228" />


## 9. Clean Up and Delete your 2 Ubuntu droplets

1. Go to the running droplets page
2. Open the Droplet's **More** menu and click **Destroy**.
3. Confirm the deletion.


## Troubleshooting

| Problem | Cause and fix |
|---|---|
| `401 Unauthorized` on login | Wrong credentials, user lacks a Docker role, or the Docker Bearer Token Realm is inactive or ordered too low. |
| Login works manually but fails in Jenkins | Jenkins runs as the `jenkins` user, not root. Log in inside the job's shell step. |
| `http: server gave HTTP response to HTTPS client` | Add the registry to `insecure-registries` and restart Docker. |
| `permission denied` on the Docker socket | Add the `jenkins` user to the `docker` group and restart Jenkins. |
| Plaintext credentials warning | Configure a Docker credential helper, or run `docker logout` after each job. |



## Security notes

- Never hardcode passwords in scripts or Jenkinsfiles. Use Jenkins credentials.
- Use `--password-stdin` instead of `-p`.
- Disable anonymous access unless you need it.
- Use HTTPS in production.





