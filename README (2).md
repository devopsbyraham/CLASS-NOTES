# 🐳 Docker & Containerization --- Complete DevOps Notes

> Beginner-friendly concepts, hands-on commands, Dockerfiles, Compose,
> Swarm, security, Jenkins CI/CD, and AWS ECS/ECR.

![Docker](https://img.shields.io/badge/Docker-Containerization-2496ED?logo=docker&logoColor=white)
![DevOps](https://img.shields.io/badge/Focus-DevOps-0A66C2)
![Level](https://img.shields.io/badge/Level-Beginner_to_Advanced-success)

## 📚 Table of Contents

-   [How to use this handbook](#how-to-use-this-handbook)
-   [1. Application Architecture](#1-application-architecture)
-   [Monolithic architecture](#monolithic-architecture)
-   [Microservices architecture](#microservices-architecture)
-   [2. Virtualization and
    Containerization](#2-virtualization-and-containerization)
-   [3. Container Runtime and Tooling](#3-container-runtime-and-tooling)
-   [4. Docker Architecture](#4-docker-architecture)
-   [5. Docker Installation](#5-docker-installation)
-   [Amazon Linux (package availability varies by
    release)](#amazon-linux-package-availability-varies-by-release)
-   [Ubuntu (distribution package)](#ubuntu-distribution-package)
-   [6. Essential Docker Commands](#6-essential-docker-commands)
-   [7. Working Inside a Container](#7-working-inside-a-container)
-   [8. Commit a Container as an
    Image](#8-commit-a-container-as-an-image)
-   [9. Dockerfile](#9-dockerfile)
-   [Common Dockerfile instructions](#common-dockerfile-instructions)
-   [CMD vs ENTRYPOINT](#cmd-vs-entrypoint)
-   [Dockerfile example 1 -- install
    packages](#dockerfile-example-1-install-packages)
-   [Dockerfile example 2 -- copy application
    files](#dockerfile-example-2-copy-application-files)
-   [Dockerfile example 3 -- Apache web
    application](#dockerfile-example-3-apache-web-application)
-   [Docker build context and
    .dockerignore](#docker-build-context-and-dockerignore)
-   [10. Multi-stage Docker Builds](#10-multi-stage-docker-builds)
-   [11. Docker Compose](#11-docker-compose)
-   [Install Compose plugin (recommended where
    available)](#install-compose-plugin-recommended-where-available)
-   [Compose file -- four web services](#compose-file-four-web-services)
-   [Compose commands](#compose-commands)
-   [12. Docker Hub -- Push and Pull
    Images](#12-docker-hub-push-and-pull-images)
-   [13. Docker Image Save, Load and
    Compression](#13-docker-image-save-load-and-compression)
-   [14. Docker Swarm](#14-docker-swarm)
-   [Swarm ports to allow between
    nodes](#swarm-ports-to-allow-between-nodes)
-   [Create a three-node cluster](#create-a-three-node-cluster)
-   [Deploy and manage a service](#deploy-and-manage-a-service)
-   [Node management](#node-management)
-   [15. Docker Networking](#15-docker-networking)
-   [16. Portainer](#16-portainer)
-   [17. Docker Volumes and Persistent
    Storage](#17-docker-volumes-and-persistent-storage)
-   [Method 1 -- VOLUME in Dockerfile](#method-1-volume-in-dockerfile)
-   [Method 2 -- named volume from CLI](#method-2-named-volume-from-cli)
-   [Method 3 -- explicit volume mount](#method-3-explicit-volume-mount)
-   [Bind mount -- host to container](#bind-mount-host-to-container)
-   [Volume management](#volume-management)
-   [18. Container Resource
    Management](#18-container-resource-management)
-   [19. Running Common Tools as
    Containers](#19-running-common-tools-as-containers)
-   [20. Container Security -- Trivy](#20-container-security-trivy)
-   [Install (example using current release
    guidance)](#install-example-using-current-release-guidance)
-   [Common scan commands](#common-scan-commands)
-   [21. SonarQube vs OWASP Dependency-Check vs
    Trivy](#21-sonarqube-vs-owasp-dependency-check-vs-trivy)
-   [22. Jenkins + Docker + DevSecOps
    Lab](#22-jenkins-docker-devsecops-lab)
-   [Install Java and Jenkins on
    Ubuntu](#install-java-and-jenkins-on-ubuntu)
-   [Install Docker and Trivy](#install-docker-and-trivy)
-   [Jenkins plugins/tools in the source
    lab](#jenkins-pluginstools-in-the-source-lab)
-   [Declarative Jenkins pipeline -- cleaned
    example](#declarative-jenkins-pipeline-cleaned-example)
-   [23. Production-level Docker Interview
    Topics](#23-production-level-docker-interview-topics)
-   [How to reduce image size](#how-to-reduce-image-size)
-   [Useful production commands](#useful-production-commands)
-   [Docker Scout](#docker-scout)
-   [Dangling images](#dangling-images)
-   [24. Amazon ECS and ECR](#24-amazon-ecs-and-ecr)
-   [Amazon ECS](#amazon-ecs)
-   [ECS launch types / capacity](#ecs-launch-types-capacity)
-   [Task definition fields](#task-definition-fields)
-   [ECS service](#ecs-service)
-   [ECR](#ecr)
-   [25. Docker Compose vs ECS](#25-docker-compose-vs-ecs)
-   [26. Deploy an application to ECS using
    ECR](#26-deploy-an-application-to-ecs-using-ecr)
-   [Step 1 -- prepare a build host](#step-1-prepare-a-build-host)
-   [Step 2 -- create the application
    image](#step-2-create-the-application-image)
-   [Step 3 -- create ECR repository and
    push](#step-3-create-ecr-repository-and-push)
-   [Step 4 -- create ECS task
    definition](#step-4-create-ecs-task-definition)
-   [Step 5 -- create an ECS cluster](#step-5-create-an-ecs-cluster)
-   [Step 6 -- create an ECS service](#step-6-create-an-ecs-service)
-   [27. Important corrections and production
    cautions](#27-important-corrections-and-production-cautions)
-   [28. Interview quick revision](#28-interview-quick-revision)
-   [29. Original source coverage](#29-original-source-coverage)

------------------------------------------------------------------------

Concepts • Architecture • Commands • Dockerfiles • Compose • Swarm •
Security • Jenkins • AWS ECS/ECR

## How to use this handbook

These notes are organized from the uploaded classroom notes. Source
concepts and lab examples are retained, with technical clarifications
called out where a statement or command needs qualification. Replace
example usernames, image names, passwords, regions, account IDs and
repository names with your own values.

## 1. Application Architecture

Application: A collection of services that work together to deliver an
application.

### Monolithic architecture

Multiple application functions/services are packaged and deployed
together, commonly as one deployable unit and often sharing one
database.

### Microservices architecture

An application is split into smaller, independently deployable services.
Services may run on separate instances/containers and may own separate
data stores.

**Selection:** Choose architecture based on user scale, application
complexity, team capability, operational maturity and cost---not simply
because microservices are popular.

**Factors in the classroom notes:** Cost, maintenance and time.

## 2. Virtualization and Containerization

Virtualization: Using a physical machine's hardware resources to create
virtual machines, each typically running its own guest operating system.

Containerization: Packaging an application with its runtime dependencies
and configuration so it can run consistently in an isolated container.

-   A VM generally virtualizes hardware and runs a guest OS.
-   A container isolates processes while sharing the host OS kernel.
-   A container image contains application files, libraries and
    user-space components; it does not normally contain an independent
    bootable kernel.
-   Analogy: VM image is often compared with an AMI; a container is
    created from a container image. **Example:** PUBG is the
    application; its maps, libraries and runtime requirements are
    dependencies. A cake is the application; a knife is an example
    dependency/tool.

## 3. Container Runtime and Tooling

Container tools/runtimes named in the notes: Docker, containerd, rkt,
CRI-O, Podman and Kata Containers.

-   Docker is an open-source platform/tooling ecosystem for building,
    distributing and running containers.

-   Docker was publicly introduced in 2013. It was created by Solomon
    Hykes and the team at dotCloud; the project is primarily written in
    Go.

-   Docker uses host resources such as CPU, memory, storage and
    networking.

-   Docker runs across major operating systems; Linux containers use the
    Linux kernel. On macOS and Windows, Docker Desktop commonly uses a
    Linux VM for Linux containers. \## 4. Docker Architecture

-   Docker client: CLI/API interface through which users issue commands
    such as docker build, pull and run.

-   Docker daemon (dockerd): Background service that manages Docker
    objects and communicates with container runtimes.

-   Docker host: Machine or environment where the Docker Engine runs.

-   Registry: Stores and distributes container images, for example
    Docker Hub or Amazon ECR.

-   Image: Immutable, layered template used to create containers.

-   Container: Runtime instance of an image. Typical flow: Docker CLI →
    Docker Engine/daemon → image/container operations; images can be
    pulled from or pushed to a registry.

## 5. Docker Installation

### Amazon Linux (package availability varies by release)

``` bash
sudo yum update -y
sudo yum install docker -y
sudo systemctl enable --now docker
sudo systemctl status docker
docker --version
```

### Ubuntu (distribution package)

``` bash
sudo apt update
sudo apt install docker.io -y
sudo systemctl enable --now docker
sudo systemctl status docker
docker --version
sudo docker run hello-world
```

**Permissions:** For labs, use sudo or add the user to the docker group
and start a new login session. Membership in the docker group is
effectively root-level access. Do not use chmod 777 on
/var/run/docker.sock.

## 6. Essential Docker Commands

``` bash
# Images
docker pull ubuntu:22.04
docker images
docker image inspect ubuntu:22.04
docker image history ubuntu:22.04

# Containers
docker run -it --name cont1 ubuntu:22.04 bash
docker ps
docker ps -a
docker start cont1
docker stop cont1
docker kill cont1
docker pause cont1
docker unpause cont1
docker attach cont1
docker exec -it cont1 /bin/bash
docker inspect cont1
docker logs cont1
docker rm cont1

# Remove images
docker rmi IMAGE
docker image prune
```

**Detach from an interactive container:** Press Ctrl+P, then Ctrl+Q.
This detaches without stopping the container.

**Stop vs kill:** docker stop asks the main process to terminate
gracefully and waits for the timeout; docker kill sends SIGKILL by
default.

## 7. Working Inside a Container

``` bash
docker pull ubuntu:22.04
docker run -it --name cont1 ubuntu:22.04 bash

apt update
apt install -y git apache2 python3
git --version
apache2 -v
python3 --version

# Detach: Ctrl+P, Ctrl+Q
docker ps -a
docker attach cont1
```

Package managers from the notes: apt is used on Debian/Ubuntu; yum is
used on older RHEL-family/Amazon Linux releases. Newer RHEL-family
systems may use dnf.

## 8. Commit a Container as an Image

docker commit creates a new image from a container's filesystem changes.
It is useful for learning and quick experiments, but repeatable
production images should normally be built from a Dockerfile.

``` bash
docker commit cont1 raham:v1
docker run -it --name cont2 raham:v1 bash
```

## 9. Dockerfile

A Dockerfile is a text file containing instructions used by docker build
to create an image. The conventional filename is Dockerfile (capital D,
no extension).

### Common Dockerfile instructions

-   FROM --- selects the base image.
-   RUN --- executes commands while building the image; creates image
    layers.
-   CMD --- default command/arguments when a container starts; can be
    overridden.
-   ENTRYPOINT --- configures the executable; commonly used with CMD for
    default arguments.
-   COPY --- copies files from the build context into the image.
-   ADD --- copies files and supports additional behavior such as local
    tar extraction and remote URL retrieval; prefer COPY for ordinary
    copying.
-   WORKDIR --- sets the working directory for subsequent instructions.
-   ENV --- sets environment variables in the image/container.
-   ARG --- build-time variable; not the same as runtime ENV.
-   LABEL --- adds image metadata.
-   EXPOSE --- documents the container port; it does not publish the
    port by itself.
-   VOLUME --- declares a mount point for persistent/external data. \###
    CMD vs ENTRYPOINT

``` dockerfile
FROM ubuntu:22.04
ENTRYPOINT ["sleep"]
CMD ["1000"]
```

Result: the container runs sleep 1000 by default. CMD supplies default
arguments to ENTRYPOINT; command-line arguments can replace CMD.

### Dockerfile example 1 -- install packages

``` dockerfile
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y apache2 python3 \
    && rm -rf /var/lib/apt/lists/
CMD ["bash"]
```

**Correction:** Installing a long-running service with CMD apt install
... is not the right pattern. Install packages with RUN during image
build; CMD should start the application process.

### Dockerfile example 2 -- copy application files

``` dockerfile
FROM ubuntu:22.04
COPY index.html /tmp/index.html
WORKDIR /tmp
ENV APP_USER=raham
ENV APP_CLIENT=swiggy
```

### Dockerfile example 3 -- Apache web application

``` dockerfile
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y apache2 \
    && rm -rf /var/lib/apt/lists/
COPY index.html /var/www/html/index.html
EXPOSE 80
CMD ["/usr/sbin/apachectl", "-D", "FOREGROUND"]
```

``` bash
# Build and run
docker build -t movies:v1 .
docker run -d --name movies -p 8081:80 movies:v1
docker ps
docker logs movies
```

### Docker build context and .dockerignore

The final dot in docker build -t movies:v1 . means the current directory
is the build context. Use .dockerignore to keep unnecessary files,
secrets, Git history and local build artifacts out of the context.

``` bash
.git
node_modules
.env
*.log
tmp/
```

## 10. Multi-stage Docker Builds

A multi-stage build uses more than one FROM instruction. One stage
builds or prepares artifacts; a later stage copies only the required
output into a smaller runtime image.

``` dockerfile
# Example structure – static site
FROM node:22 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM nginx:stable-alpine
COPY --from=builder /app/dist/ /usr/share/nginx/html/
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
```

-   Benefits: smaller runtime image, fewer build tools in production,
    reduced attack surface and clearer build stages.
-   Use a minimal trusted base image.
-   Reduce unnecessary layers and combine related package-manager
    operations.
-   Use .dockerignore.
-   Do not copy secrets into image layers. \## 11. Docker Compose

Docker Compose defines and manages a multi-container application,
usually on one Docker host, using a YAML Compose file.

### Install Compose plugin (recommended where available)

``` bash
# Ubuntu package route, if the package is available
sudo apt update
sudo apt install docker-compose-plugin -y
docker compose version
```

**Alternative:** The original notes install the standalone
docker-compose binary. Current Docker Compose V2 usage is generally
docker compose (space), while older installations use docker-compose
(hyphen).

### Compose file -- four web services

``` yaml
services:
  movies:
    image: movies:v1
    ports:
      - "81:80"

  train:
    image: train:v1
    ports:
      - "82:80"

  dth:
    image: dth:v1
    ports:
      - "83:80"

  recharge:
    image: recharge:v1
    ports:
      - "84:80"
```

### Compose commands

``` bash
docker compose up -d
docker compose ps
docker compose logs
docker compose logs -f movies
docker compose stop
docker compose start
docker compose restart
docker compose pause
docker compose unpause
docker compose down

# Use a non-default filename
docker compose -f raham.yml up -d
docker compose -f raham.yml ps
docker compose -f raham.yml down
```

**Scaling:** For scalable services, use docker compose up -d --scale
train=3 where the service definition supports it. Avoid fixed host-port
conflicts when scaling replicas.

## 12. Docker Hub -- Push and Pull Images

A local image is available on the local Docker host. A registry such as
Docker Hub or Amazon ECR lets other authorized systems pull the image.

``` bash
# Sign in (use a personal access token where supported)
docker login

# Tag a local image for your Docker Hub namespace
docker tag movies:v1 YOUR_DOCKERHUB_USERNAME/movies:v1

# Push
docker push YOUR_DOCKERHUB_USERNAME/movies:v1

# Pull on another machine
docker pull YOUR_DOCKERHUB_USERNAME/movies:v1
```

**Best practice:** Use explicit version tags rather than relying only on
latest. Never put registry passwords or access tokens in scripts or
Dockerfiles.

## 13. Docker Image Save, Load and Compression

``` bash
# Save image to a tar archive
docker image save -o swiggy-v1.tar swiggy:v1

# Remove local image (optional)
docker rmi swiggy:v1

# Load image from archive
docker image load -i swiggy-v1.tar

# Compress archive
gzip -k swiggy-v1.tar
# Restore
gunzip -k swiggy-v1.tar.gz
```

**Correction:** gzip creates .gz files; it does not create a ZIP
archive. Use zip/unzip for .zip files.

## 14. Docker Swarm

Docker Swarm is Docker Engine's native container orchestration mode. It
groups Docker hosts into a cluster and schedules services across nodes.

-   Manager node: maintains cluster state, schedules tasks and manages
    the Swarm.

-   Worker node: runs tasks assigned by managers.

-   Service: desired-state definition for an application, including
    image, replicas, ports and other settings.

-   Task: an individual unit of work scheduled by Swarm, usually a
    container.

-   The manager provides join tokens for workers and additional
    managers. \### Swarm ports to allow between nodes

-   TCP 2377 --- cluster management traffic.

-   TCP/UDP 7946 --- node communication and discovery.

-   UDP 4789 --- overlay network traffic. \### Create a three-node
    cluster

``` bash
# On all nodes: install Docker and start it
sudo systemctl enable --now docker

# Set hostnames as appropriate
sudo hostnamectl set-hostname manager
# On other hosts use worker-1 and worker-2

# On manager
docker swarm init --advertise-addr MANAGER_PRIVATE_IP

# Copy the worker join command printed by the manager
# Run that command on each worker

# On manager
docker node ls
```

### Deploy and manage a service

``` bash
docker service create \
  --name movies \
  --replicas 3 \
  --publish published=8081,target=80 \
  YOUR_DOCKERHUB_USERNAME/movies:v1

docker service ls
docker service inspect movies
docker service ps movies
docker service scale movies=10
docker service scale movies=3
docker service logs movies
docker service rollback movies
docker service rm movies
```

**Self-healing:** Swarm reconciles the service's desired replica count.
If a task/container fails, Swarm attempts to schedule a replacement.

**Important clarification:** Standalone containers created with docker
run are not automatically replicated by Swarm. Deploy a service or stack
to get Swarm scheduling and desired-state management.

### Node management

``` bash
# Worker leaves the swarm
docker swarm leave

# Manager generates a fresh worker join command
docker swarm join-token worker

# Generate manager join command
docker swarm join-token manager

# Drain a node before maintenance
docker node update --availability drain NODE

# Remove a node after it has left / is down
docker node rm NODE
```

## 15. Docker Networking

Docker networks allow containers to communicate with one another and
with external systems.

-   Bridge: default network driver for containers on a single Docker
    host; user-defined bridge networks provide DNS-based container-name
    discovery.
-   Overlay: connects services/containers across multiple Docker hosts;
    commonly used with Swarm.
-   Host: container shares the host network namespace; port publishing
    is not used in the usual way.
-   None: disables container networking except loopback.

``` bash
docker network create app-net
docker network ls
docker network inspect app-net
docker network connect app-net cont1
docker network disconnect app-net cont1
docker network rm app-net
docker network prune

# Start a container on a network
docker run -it --name app1 --network app-net ubuntu:22.04 bash
```

For a connectivity lab, install ping in the test container with apt-get
update && apt-get install -y iputils-ping, then ping another container
by its name on the same user-defined bridge network.

## 16. Portainer

Portainer provides a web-based management UI for Docker environments and
clusters. It has Portainer Server and Portainer Agent components.

``` bash
# Example Swarm deployment from the official Portainer documentation
curl -L https://downloads.portainer.io/ce2-16/portainer-agent-stack.yml \
  -o portainer-agent-stack.yml

docker stack deploy -c portainer-agent-stack.yml portainer
docker stack services portainer
```

**Security:** Use a currently supported Portainer release and its
current official installation instructions. Restrict access to the
management UI, use TLS and strong authentication, and do not expose
management ports publicly.

## 17. Docker Volumes and Persistent Storage

Containers are designed to be replaceable. A Docker volume stores data
outside a container's writable layer so it can survive container
recreation.

-   Named volume: managed by Docker; commonly stored under
    /var/lib/docker/volumes on Linux.
-   Bind mount: maps a specific host path into a container.
-   tmpfs mount: stores temporary data in host memory (Linux).
-   A volume can be mounted by multiple containers, subject to
    application-level consistency and access requirements. \### Method 1
    -- VOLUME in Dockerfile

``` dockerfile
FROM ubuntu:22.04
VOLUME ["/volume1"]
```

``` bash
docker build -t raham-volume:v1 .
docker run -it --name cont1 raham-volume:v1 bash
# In the container
cd /volume1
touch file{1..5}
exit

# Share the volumes configured on cont1
docker run -it --name cont2 --volumes-from cont1 ubuntu:22.04 bash
```

### Method 2 -- named volume from CLI

``` bash
docker volume create volume2
docker run -it --name cont4 -v volume2:/volume2 ubuntu:22.04 bash
# In container
touch /volume2/java{1..5}
exit

docker run -it --name cont5 --volumes-from cont4 ubuntu:22.04 bash
```

### Method 3 -- explicit volume mount

``` bash
docker volume ls
docker volume create volume3
docker volume inspect volume3

docker run -it --name cont6 \
  --mount source=volume3,target=/abc \
  ubuntu:22.04 bash
```

### Bind mount -- host to container

``` bash
mkdir -p /root/appdata
touch /root/appdata/raham{1..5}

docker run -it --name bind-demo \
  --mount type=bind,source=/root/appdata,target=/data \
  ubuntu:22.04 bash
```

### Volume management

``` bash
docker volume ls
docker volume create my-volume
docker volume inspect my-volume
docker volume rm my-volume
docker volume prune
```

**Caution:** Volume prune removes unused volumes. Confirm that important
data is backed up before pruning.

## 18. Container Resource Management

By default, containers can consume host resources subject to host
capacity and runtime settings. Set CPU and memory limits to protect the
host and neighboring workloads.

``` bash
# Live resource usage
docker stats

# Start with resource limits
docker run -it --name cont7 \
  --cpus="0.1" \
  --memory="300m" \
  ubuntu:22.04 bash

# Update limits
docker update --cpus="0.7" --memory="300m" cont7
```

## 19. Running Common Tools as Containers

``` bash
# Jenkins (lab example)
docker run -d --name jenkins \
  -p 8080:8080 -p 50000:50000 \
  jenkins/jenkins:lts

# Prometheus (image and configuration should be selected for your lab)
docker run -d --name prometheus -p 9090:9090 prom/prometheus

# Grafana
docker run -d --name grafana -p 3000:3000 grafana/grafana
```

**Production note:** Persist Jenkins, Prometheus and Grafana data using
volumes, pin image versions, configure authentication and TLS, and
manage configuration explicitly.

## 20. Container Security -- Trivy

Trivy is an open-source security scanner that can detect
vulnerabilities, misconfigurations, secrets and other risks in container
images, filesystems, repositories, Kubernetes and IaC, depending on the
scan mode.

### Install (example using current release guidance)

The source notes use a historical Trivy 0.18.3 binary. Prefer the
current official installation instructions for your OS and CPU
architecture.

### Common scan commands

``` bash
# Scan a local or remote image
trivy image ubuntu:22.04
trivy image nginx:1.19.6

# Scan filesystem
trivy fs .

# Scan repository
trivy repo .

# Example JSON output
trivy image --format json --output trivy-report.json ubuntu:22.04
```

Trivy uses vulnerability intelligence from multiple ecosystem sources,
including operating-system and language-package advisories. Findings may
include CVEs, misconfigurations and exposed secrets.

## 21. SonarQube vs OWASP Dependency-Check vs Trivy

-   SonarQube: static analysis of source code for bugs, code smells and
    security issues.
-   OWASP Dependency-Check: analyzes third-party dependencies and maps
    known vulnerable components.
-   Trivy: scans images, filesystems, repositories, Kubernetes and IaC
    for vulnerabilities, misconfigurations and secrets. **Memory aid:**
    Source-code quality/security → SonarQube; third-party dependency
    vulnerabilities → OWASP Dependency-Check; container/image and
    broader artifact scanning → Trivy.

**Clarification:** OWASP is an organization and a collection of projects
and guidance---not a single live-application scanner. Dependency-Check
is an SCA/dependency analysis tool; dynamic application testing requires
a DAST tool.

## 22. Jenkins + Docker + DevSecOps Lab

The source lab uses an Ubuntu EC2 instance, Jenkins, Git, Docker and
Trivy, followed by Jenkins plugins and a pipeline that checks out
source, scans code/dependencies, builds an image, pushes it and runs a
container.

### Install Java and Jenkins on Ubuntu

``` bash
sudo apt update
sudo apt install -y fontconfig openjdk-21-jre
java -version

# Add the official Jenkins repository/key using the current
# Jenkins installation instructions for your Ubuntu release.
# Then install:
sudo apt update
sudo apt install -y jenkins
sudo systemctl enable --now jenkins
sudo systemctl status jenkins
```

### Install Docker and Trivy

``` bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker

# Safer access: add Jenkins to the docker group, then restart Jenkins.
# Note: Docker group membership grants root-equivalent privileges.
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins

# Install Trivy using the current official repository/package instructions.
trivy --version
```

**Do not use:** chmod 777 /var/run/docker.sock. It grants broad access
to the Docker daemon.

### Jenkins plugins/tools in the source lab

-   Sonar Scanner
-   NodeJS
-   OWASP Dependency-Check
-   Docker Pipeline
-   Eclipse Temurin installer
-   Pipeline Stage View \### Declarative Jenkins pipeline -- cleaned
    example

``` groovy
pipeline {
    agent any

    tools {
        jdk 'jdk17'
        nodejs 'node20'
    }

    environment {
        SCANNER_HOME = tool 'mysonar'
        IMAGE_NAME = 'YOUR_DOCKERHUB_USERNAME/mydockerproject:zomato'
    }

    stages {
        stage('Clean Workspace') {
            steps {
                cleanWs()
            }
        }

        stage('Checkout') {
            steps {
                git branch: 'main',
                    url: 'https://github.com/devops0014/Zomato-Project.git'
            }
        }

        stage('SonarQube Analysis') {
            steps {
                withSonarQubeEnv('mysonar') {
                    sh '''
                      "$SCANNER_HOME/bin/sonar-scanner" \
                        -Dsonar.projectName=zomato \
                        -Dsonar.projectKey=zomato
                    '''
                }
            }
        }

        stage('Quality Gate') {
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Install Dependencies') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Dependency Scan') {
            steps {
                dependencyCheck(
                    additionalArguments: '--scan ./',
                    odcInstallation: 'DP-Check'
                )
                dependencyCheckPublisher(
                    pattern: '**/dependency-check-report.xml'
                )
            }
        }

        stage('Filesystem Scan') {
            steps {
                sh 'trivy fs --exit-code 1 --severity HIGH,CRITICAL .'
            }
        }

        stage('Build Image') {
            steps {
                sh 'docker build -t "$IMAGE_NAME" .'
            }
        }

        stage('Push Image') {
            steps {
                withDockerRegistry(
                    credentialsId: 'dockerhub-credentials',
                    url: 'https://index.docker.io/v1/'
                ) {
                    sh 'docker push "$IMAGE_NAME"'
                }
            }
        }

        stage('Image Scan') {
            steps {
                sh 'trivy image --exit-code 1 --severity HIGH,CRITICAL "$IMAGE_NAME"'
            }
        }

        stage('Run Container') {
            steps {
                sh 'docker run -d --name zomato-app -p 3000:3000 "$IMAGE_NAME"'
            }
        }
    }

    post {
        always {
            cleanWs()
        }
    }
}
```

**Before running:** Configure Jenkins tool names, SonarQube server,
credentials, Docker access, Node version, Dependency-Check installation
and the application's actual listening port. The sample is a teaching
template, not a guaranteed drop-in pipeline.

## 23. Production-level Docker Interview Topics

### How to reduce image size

-   Use multi-stage builds.
-   Choose a minimal, trusted base image.
-   Use .dockerignore.
-   Remove package-manager caches and temporary files in the same RUN
    layer.
-   Avoid installing build tools in the final runtime image.
-   Copy only required application artifacts. \### Useful production
    commands

``` bash
docker stats
docker logs CONTAINER
docker logs -f --tail 100 CONTAINER
docker exec -it CONTAINER /bin/sh
docker inspect CONTAINER
docker system df -v
docker system prune
```

**Prune warning:** docker system prune removes unused resources
(containers, networks, dangling images and build cache; options can
remove more). Review before running on production hosts.

### Docker Scout

Docker Scout helps analyze image contents and software supply-chain
risks, including known vulnerabilities and recommendations.

``` bash
docker scout quickview IMAGE
docker scout cves IMAGE
docker scout recommendations IMAGE
```

### Dangling images

Dangling images are untagged image objects, often leftover intermediate
layers or images after rebuilds. Inspect before cleanup.

``` bash
docker images -f dangling=true
docker image prune
```

## 24. Amazon ECS and ECR

### Amazon ECS

Amazon Elastic Container Service (ECS) is a managed AWS container
orchestration service used to run and manage containerized applications
as tasks and services.

-   A task definition is the blueprint for one or more containers.
-   A task is a running instantiation of a task definition.
-   A service maintains the desired number of running tasks and replaces
    unhealthy/stopped tasks as needed.
-   ECS integrates with load balancers and Auto Scaling to support
    application availability and scaling.
-   Tasks can run on AWS Fargate or on EC2 capacity that you manage.
    \### ECS launch types / capacity

EC2: You manage the EC2 capacity, patching, scaling and underlying
hosts; the ECS agent registers instances with the cluster.

Fargate: Serverless compute for containers. AWS manages the underlying
infrastructure; you specify task CPU/memory and pay for the resources
requested and duration used.

### Task definition fields

-   Container image URI.
-   CPU and memory requirements.
-   Network mode and port mappings.
-   Logging configuration.
-   Startup command and environment configuration.
-   Volumes and mount points.
-   Task execution role and task role.
-   Health checks and essential-container behavior. \### ECS service

An ECS service maintains the desired count of tasks, integrates with
deployment configuration and can register tasks with a load balancer
target group.

### ECR

Amazon Elastic Container Registry (ECR) is a managed container image
registry. It supports private repositories, IAM-based access, image
scanning options, replication, lifecycle policies and OCI-compatible
artifacts.

## 25. Docker Compose vs ECS

-   Docker Compose is primarily used to define and operate
    multi-container applications, commonly on a single Docker host.
-   ECS is a cluster-level AWS orchestration service designed to
    schedule and maintain tasks across Fargate or EC2 capacity.
-   ECS integrates with AWS IAM, networking, load balancing, service
    discovery, logging and scaling features.
-   Compose alone does not provide the same managed multi-host
    scheduling and AWS service integrations as ECS. \## 26. Deploy an
    application to ECS using ECR

The source lab uses the Mumbai region (ap-south-1), an EC2 build host, a
Netflix-clone application, an ECR repository, a Fargate task definition,
an ECS cluster and an ECS service.

### Step 1 -- prepare a build host

``` bash
# Amazon Linux example
sudo yum update -y
sudo yum install -y git docker
sudo systemctl enable --now docker

# Clone application
git clone https://github.com/RAHAMSHAIK007/netflix-clone.git
cd netflix-clone
```

### Step 2 -- create the application image

``` dockerfile
# Dockerfile
FROM ubuntu:22.04
RUN apt-get update && apt-get install -y apache2 \
    && rm -rf /var/lib/apt/lists/
COPY . /var/www/html/
EXPOSE 80
CMD ["/usr/sbin/apachectl", "-D", "FOREGROUND"]
```

``` bash
docker build -t netflix:v1 .
```

### Step 3 -- create ECR repository and push

Create a private ECR repository, for example netflix, in ap-south-1.
Authenticate using the AWS CLI and an IAM identity with the required ECR
permissions.

``` bash
aws ecr get-login-password --region ap-south-1 | \
  docker login --username AWS --password-stdin \
  ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com

docker tag netflix:v1 \
  ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/netflix:v1

docker push \
  ACCOUNT_ID.dkr.ecr.ap-south-1.amazonaws.com/netflix:v1
```

**Security correction:** Prefer an attached EC2 instance role or another
short-lived credential mechanism over hardcoding AWS access keys.
Replace ACCOUNT_ID with your AWS account ID.

Explore ECR repository settings: image scanning, permissions,
replication, pull-through cache and lifecycle policies.

### Step 4 -- create ECS task definition

-   Choose Fargate compatibility.
-   Set a task family name such as netflix.
-   Specify the ECR image URI.
-   Configure CPU, memory, container port and awslogs logging.
-   Select or create the task execution role.
-   Configure the task role only if the application itself needs AWS API
    access. \### Step 5 -- create an ECS cluster

Create an ECS cluster in the required region. Fargate capacity does not
require you to create or manage an EC2 container instance cluster.

### Step 6 -- create an ECS service

-   Select the cluster and task definition revision.
-   Choose Fargate and configure the desired task count (the source lab
    uses 3).
-   Choose a VPC and private subnets; configure security groups.
-   Configure a load balancer and target group if the application needs
    inbound traffic.
-   Configure deployment health checks and autoscaling as required.
    **Cleanup:** Scale the service to zero or delete the service before
    deleting the cluster. Also clean up load balancers, target groups,
    ECR images and other billable resources when the lab is finished.

## 27. Important corrections and production cautions

-   Container images share the host kernel; they do not boot a separate
    guest OS like a VM.
-   Use ARG, not ARGS, in Dockerfiles.
-   EXPOSE is documentation; -p or Compose ports publish a port.
-   Use RUN for build-time package installation; use CMD/ENTRYPOINT to
    start the application.
-   Prefer COPY over ADD for ordinary local file copying.
-   Use docker compose for current Compose V2 syntax.
-   Use docker service create/stack deploy for Swarm-managed workloads,
    not standalone docker run, when you need orchestration.
-   Use a named volume or bind mount for persistent data; the container
    writable layer is ephemeral.
-   Avoid chmod 777 on the Docker socket and avoid hardcoded secrets.
-   Do not use old pinned Trivy versions or old Jenkins keys blindly;
    follow current official installation documentation.
-   Do not treat OWASP Dependency-Check as a DAST/live
    penetration-testing tool.
-   In ECS, distinguish task execution role (image pull/logging and
    startup integrations) from task role (permissions used by
    application code). \## 28. Interview quick revision

What is a container? An isolated running process/application created
from an image, sharing the host kernel.

What is an image? A layered, read-only template used to create
containers.

What is a Dockerfile? A declarative set of instructions used to build an
image.

RUN vs CMD? RUN executes during image build; CMD defines the default
runtime command/arguments.

CMD vs ENTRYPOINT? ENTRYPOINT defines the executable; CMD commonly
supplies default arguments.

COPY vs ADD? COPY copies build-context files; ADD has extra features
such as local tar extraction and remote URL support.

What is a volume? Docker-managed persistent storage that exists outside
a container's writable layer.

Bridge vs overlay? Bridge is typically for one Docker host; overlay
connects services across Swarm hosts.

What is Compose? A YAML-based tool for defining and managing
multi-container applications.

What is Swarm service self-healing? Swarm reconciles actual tasks toward
the desired replica count.

What is a multi-stage build? A build with multiple FROM stages that
copies only required artifacts into the final image.

What is ECS task definition? The blueprint describing containers, image,
resources, networking, roles and logging.

Task vs service in ECS? A task is a running instance; a service
maintains the desired number of tasks.

EC2 vs Fargate? EC2 requires managing compute hosts; Fargate abstracts
the underlying servers.

What is ECR? AWS managed registry for storing and distributing container
images.

## 29. Original source coverage

The handbook incorporates the subject areas and lab intent in the
uploaded notes: architecture, Docker fundamentals, installation,
commands, commit, Dockerfile, multi-stage builds, application
deployment, Compose, Docker Hub, image save/load, Swarm, networking,
Portainer, MySQL/Tomcat container examples, volumes, resource limits,
Jenkins, Trivy, SonarQube, Dependency-Check, DevSecOps pipeline,
production interview topics, ECS, ECR and Fargate deployment.

Some original values and examples (such as public usernames, passwords,
image tags, old tool versions and old download URLs) were converted to
placeholders or safer current patterns. Verify version-specific
installation steps against official vendor documentation before using
them in a live environment.

------------------------------------------------------------------------

## 🤝 Contributing

Found an error or want to add a practical lab? Open an issue or submit a
pull request with the corrected explanation, tested commands, and
expected output.

## ⚠️ Lab and production safety

-   Replace sample usernames, image names, AWS account IDs, regions, and
    repository names with your own values.
-   Do not commit passwords, access keys, tokens, or `.env` files.
-   Review destructive commands such as `docker system prune` and
    `docker volume prune` before running them.
-   Treat access to the Docker daemon as highly privileged.
-   Verify version-specific installation steps against the official
    vendor documentation before using them in production.

## 📄 License

Add a repository license before redistributing these notes publicly.
