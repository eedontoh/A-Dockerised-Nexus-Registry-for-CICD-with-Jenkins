# A-dockerised-Nexus-Registry-for-CICD-with-jenkins


A private Docker registry hosted on Sonatype Nexus Repository, run in a container and integrated with Jenkins. Jenkins builds Docker images and pushes them to the registry, and other hosts pull them from it.



## Architecture
<img width="2048" height="1152" alt="architectural diagram" src="https://github.com/user-attachments/assets/9709327d-595e-490f-83fd-817f4df70eb9" />

















## Project structure


Project Description

This demo app shows a simple user profile app set up development and deployment using 
- index.html with pure js and css styles
- nodejs backend with express module
- mongodb for data storage
- Docker for containerization
- Amazon ECR as private repo
- MongoExpress as DB UI





## Prerequisites

- A Linux server with Docker installed eg. an ubuntu droplet
- Jenkins installed with the Docker CLI available to the `jenkins` user
- Open ports: `8081` (Nexus UI) and `8083` (Docker registry)
- At least 4 GB RAM for Nexus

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
docker exec nexus cat /nexus-data/admin.password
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

## 4. Create a CI user

1. Go to **Security → Roles** and create a role with the privileges `nx-repository-view-docker-*-*`.

<img width="1680" height="1050" alt="nx-role-configuration with view* priviledges" src="https://github.com/user-attachments/assets/4b7b7377-0247-4e27-9d66-ea8125135d0e" />



<img width="1680" height="1050" alt="nx-role-configured" src="https://github.com/user-attachments/assets/a5f12efc-3d2c-4caf-8f76-1662d2ab8bc6" />



2. Go to **Security → Users** and create a user, for example `ed`, with that role.

<img width="1680" height="1050" alt="nx-usr-account-configured" src="https://github.com/user-attachments/assets/f1f6971b-cbfb-4ef2-8a81-b0eb74c691b0" />



## 5. Configure the Docker daemon (HTTP registry)

The registry uses plain HTTP, so mark it as insecure on every host that pushes or pulls:

`vim /etc/docker/daemon.json`
```json
{
  "insecure-registries": ["<SERVER_IP>:8083"]
}
```

```bash
sudo systemctl restart docker
```


<img width="1680" height="1050" alt="nx-usr-account-configured" src="https://github.com/user-attachments/assets/27945020-3ea9-4e3d-bf02-bf325834982f" />

For production, put Nexus behind a reverse proxy with TLS instead.

## 6. Test the login

```bash
docker login <SERVER_IP>:8083 -u <username>
```

You should see `Login Succeeded`.


<img width="1680" height="1050" alt="nx-usr-account-configured" src="https://github.com/user-attachments/assets/3d5ed1ad-e0a9-4bcc-9d4f-c61e23e52a8e" />


## 7. Configure Jenkins

1. Go to **Manage Jenkins → Credentials** and add a **Username with password** credential with the ID `nexus-creds`.
2. Make sure the `jenkins` user can run Docker:
   ```bash
   sudo usermod -aG docker jenkins
   sudo systemctl restart jenkins
   ```

### Freestyle job

Under **Build Environment**, enable **Use secret text(s) or file(s)**. Add a *Username and password (separated)* binding with the variables `NEXUS_USER` and `NEXUS_PASS`, using `nexus-creds`. Then add an **Execute shell** step:

```bash
echo "$NEXUS_PASS" | docker login -u "$NEXUS_USER" --password-stdin <SERVER_IP>:8083

docker build -t <SERVER_IP>:8083/myapp:${BUILD_NUMBER} .
docker push <SERVER_IP>:8083/myapp:${BUILD_NUMBER}

docker logout <SERVER_IP>:8083
```

### Pipeline (Jenkinsfile)

```groovy
pipeline {
  agent any
  environment {
    REGISTRY = '<SERVER_IP>:8083'
    IMAGE    = 'myapp'
  }
  stages {
    stage('Build') {
      steps { sh 'docker build -t $REGISTRY/$IMAGE:$BUILD_NUMBER .' }
    }
    stage('Push') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'nexus-creds',
                         usernameVariable: 'NEXUS_USER',
                         passwordVariable: 'NEXUS_PASS')]) {
          sh '''
            echo "$NEXUS_PASS" | docker login -u "$NEXUS_USER" --password-stdin $REGISTRY
            docker push $REGISTRY/$IMAGE:$BUILD_NUMBER
            docker logout $REGISTRY
          '''
        }
      }
    }
  }
}
```

## 8. Pull an image

```bash
docker pull <SERVER_IP>:8083/myapp:<tag>
```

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





