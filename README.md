# Docker Practical Task: Spring Petclinic

This repository contains the Docker practical implementation for the **Spring Petclinic** application.

The task covers:

- Creating a Dockerfile using a pre-built Spring Boot artifact
- Creating a multi-stage Dockerfile
- Running the application with MySQL using Docker Compose
- Uploading Docker images to Nexus
- Uploading Docker images to AWS ECR
- Performing an AWS ECR security scan
- Analyzing scan results

---

## Table of Contents

- [Project Overview](#project-overview)
- [Task Requirements](#task-requirements)
- [Prerequisites](#prerequisites)
- [Repository Setup](#repository-setup)
- [Practical Task 1: Dockerizing Spring Petclinic](#practical-task-1-dockerizing-spring-petclinic)
  - [Step 1: Build Application Outside Container](#step-1-build-application-outside-container)
  - [Step 2: Dockerfile Using Pre-built Artifact](#step-2-dockerfile-using-pre-built-artifact)
  - [Step 3: Build and Run Basic Docker Image](#step-3-build-and-run-basic-docker-image)
  - [Step 4: Multi-stage Dockerfile](#step-4-multi-stage-dockerfile)
  - [Step 5: Build and Run Multi-stage Image](#step-5-build-and-run-multi-stage-image)
  - [Step 6: Docker Compose Setup](#step-6-docker-compose-setup)
- [Practical Task 2: Docker Registry and Security Scan](#practical-task-2-docker-registry-and-security-scan)
  - [Part 1: Upload Docker Image to Nexus](#part-1-upload-docker-image-to-nexus)
  - [Part 2: Upload Docker Image to AWS ECR](#part-2-upload-docker-image-to-aws-ecr)
  - [Part 3: Security Scan in AWS ECR](#part-3-security-scan-in-aws-ecr)
- [Security Scan Analysis](#security-scan-analysis)
- [Useful Docker Commands](#useful-docker-commands)
- [Final Outcome](#final-outcome)
- [Conclusion](#conclusion)

---

# Project Overview

The purpose of this practical task is to understand how Docker is used in real-world application deployment.

The selected application is **Spring Petclinic**, a sample Spring Boot application.

In this task, the application is containerized in two ways:

1. Using a pre-built JAR artifact
2. Using a multi-stage Docker build

After that, the application is connected with a MySQL database using Docker Compose.

Finally, the Docker image is pushed to private Docker registries:

- Nexus Docker Repository
- AWS Elastic Container Registry

AWS ECR image scanning is also enabled to identify vulnerabilities in the uploaded Docker image.

---

# Task Requirements

## Practical Task 1

The requirements for Practical Task 1 are:

- Fork the Spring Petclinic repository
- Clone the repository locally
- Build the application outside the container
- Create a Dockerfile using the pre-built artifact
- Copy the artifact from the `target` folder into the image
- Run the application inside the container
- Create a multi-stage Dockerfile
- Build the application inside the first stage
- Keep only required files in the final runtime image
- Create Docker Compose configuration
- Run two containers:
  - Spring Petclinic application
  - MySQL database
- Provide database credentials using environment variables
- Allow the application to connect to the database automatically

## Practical Task 2

The requirements for Practical Task 2 are:

- Create and configure Docker repository in Nexus
- Upload Spring Petclinic image to Nexus
- Create and configure repository in AWS ECR
- Upload Spring Petclinic image to AWS ECR
- Enable security scanning in ECR
- Get scan report
- Analyze scan results

---

# Prerequisites

Before starting, the following tools should be installed:

```bash
git --version
docker --version
docker compose version
java -version
mvn -version
aws --version
```

Required tools:

- Git
- Docker
- Docker Compose
- Java 17
- Maven or Maven Wrapper
- AWS CLI
- Nexus Repository Manager
- AWS account with ECR access

---

# Repository Setup

First, fork the official Spring Petclinic repository:

```text
https://github.com/spring-projects/spring-petclinic
```

Then clone the forked repository:

```bash
git clone https://github.com/<your-github-username>/spring-petclinic.git
cd spring-petclinic
```

Example:

```bash
git clone https://github.com/npahwai-png/spring-petclinic.git
cd spring-petclinic
```

---

# Practical Task 1: Dockerizing Spring Petclinic

---

## Step 1: Build Application Outside Container

Spring Petclinic is a Maven-based Spring Boot application.

To build the application locally, run:

```bash
./mvnw clean package -DskipTests
```

After successful build, the JAR file will be generated inside the `target` directory.

Check the generated artifact:

```bash
ls target/
```

Expected output:

```text
spring-petclinic-*.jar
```

This JAR file will be copied into the Docker image in the next step.

---

## Step 2: Dockerfile Using Pre-built Artifact

Create a file named:

```text
Dockerfile.basic
```

Add the following code:

```dockerfile
FROM eclipse-temurin:17-jdk-jammy

WORKDIR /app

COPY target/spring-petclinic-*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

## Dockerfile Explanation

| Instruction | Explanation |
|---|---|
| `FROM eclipse-temurin:17-jdk-jammy` | Uses Java 17 base image |
| `WORKDIR /app` | Creates and sets `/app` as working directory |
| `COPY target/spring-petclinic-*.jar app.jar` | Copies the built JAR file into the image |
| `EXPOSE 8080` | Documents that application uses port 8080 |
| `ENTRYPOINT ["java", "-jar", "app.jar"]` | Runs the Spring Boot application |

---

## Step 3: Build and Run Basic Docker Image

Build the Docker image using the basic Dockerfile:

```bash
docker build -f Dockerfile.basic -t petclinic:basic .
```

Run the container:

```bash
docker run -p 8080:8080 petclinic:basic
```

Open the application in browser:

```text
http://localhost:8080
```

Expected result:

```text
Spring Petclinic application should open successfully.
```

---

## Step 4: Multi-stage Dockerfile

Create another file named:

```text
Dockerfile.multi
```

Add the following code:

```dockerfile
# Stage 1: Build the application
FROM maven:3.9.9-eclipse-temurin-17 AS builder

WORKDIR /build

COPY . .

RUN mvn clean package -DskipTests


# Stage 2: Runtime image
FROM eclipse-temurin:17-jre-jammy

WORKDIR /app

COPY --from=builder /build/target/spring-petclinic-*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

---

## Why Multi-stage Dockerfile?

A multi-stage Dockerfile is better than a normal Dockerfile because:

- The application is built inside Docker
- Maven is used only in the build stage
- Maven dependencies are not included in the final image
- Final image contains only Java runtime and JAR file
- Image size is reduced
- It follows production best practices

---

## Step 5: Build and Run Multi-stage Image

Build the multi-stage image:

```bash
docker build -f Dockerfile.multi -t petclinic:multi .
```

Run the image:

```bash
docker run -p 8080:8080 petclinic:multi
```

Verify application:

```text
http://localhost:8080
```

Expected output:

```text
Spring Petclinic application should run successfully on port 8080.
```

---

## Step 6: Docker Compose Setup

Docker Compose is used to run multiple containers together.

In this task, two containers are used:

1. Spring Petclinic application container
2. MySQL database container

Spring Petclinic supports MySQL profile, so we configure the application to connect with MySQL.

Create a file named:

```text
docker-compose.yml
```

Add the following code:

```yaml
services:
  db:
    image: mysql:8
    container_name: petclinic-db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    ports:
      - "3306:3306"
    healthcheck:
      test: ["CMD-SHELL", "mysqladmin ping -h localhost -u root -p$MYSQL_ROOT_PASSWORD"]
      interval: 10s
      timeout: 5s
      retries: 10

  app:
    build:
      context: .
      dockerfile: Dockerfile.multi
    container_name: petclinic-app
    restart: always
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: ${SPRING_PROFILES_ACTIVE}
      SPRING_DATASOURCE_URL: ${SPRING_DATASOURCE_URL}
      SPRING_DATASOURCE_USERNAME: ${SPRING_DATASOURCE_USERNAME}
      SPRING_DATASOURCE_PASSWORD: ${SPRING_DATASOURCE_PASSWORD}
```

---

## Environment Variables

Create a `.env` file in the project root directory.

```env
MYSQL_ROOT_PASSWORD=root
MYSQL_DATABASE=petclinic
MYSQL_USER=petuser
MYSQL_PASSWORD=petpass

SPRING_PROFILES_ACTIVE=mysql
SPRING_DATASOURCE_URL=jdbc:mysql://db:3306/petclinic
SPRING_DATASOURCE_USERNAME=petuser
SPRING_DATASOURCE_PASSWORD=petpass
```

The `.env` file is used by Docker Compose to inject values into the containers.

Important:

```text
Do not commit real production credentials to GitHub.
```

---

## Run Docker Compose

Start the application and database:

```bash
docker compose up --build
```

For older Docker Compose versions:

```bash
docker-compose up --build
```

Check running containers:

```bash
docker ps
```

Expected containers:

```text
petclinic-db
petclinic-app
```

Open the application:

```text
http://localhost:8080
```

Expected application logs:

```text
The following 1 profile is active: "mysql"
Tomcat started on port 8080
Started PetClinicApplication
Database JDBC URL [jdbc:mysql://db:3306/petclinic]
```

Stop the containers:

```bash
docker compose down
```

---

# Practical Task 2: Docker Registry and Security Scan

---

# Part 1: Upload Docker Image to Nexus

---

## 1. Start Nexus Repository Manager

If Nexus is not running, start it using Docker:

```bash
docker run -d \
  --name nexus \
  -p 8081:8081 \
  -p 8083:8083 \
  sonatype/nexus3
```

Open Nexus in browser:

```text
http://localhost:8081
```

Get the initial admin password:

```bash
docker exec -it nexus cat /nexus-data/admin.password
```

Login with:

```text
Username: admin
Password: <password-from-container>
```

---

## 2. Create Docker Hosted Repository in Nexus

In Nexus UI, go to:

```text
Settings → Repositories → Create repository
```

Select:

```text
docker (hosted)
```

Use the following configuration:

| Field | Value |
|---|---|
| Name | docker-hosted |
| HTTP Port | 8083 |
| Docker V1 API | Disabled |
| Deployment Policy | Allow redeploy |

Save the repository.

---

## 3. Login to Nexus Docker Registry

Run:

```bash
docker login localhost:8083
```

Expected output:

```text
Login Succeeded
```

---

## 4. Tag Docker Image for Nexus

Tag the multi-stage image:

```bash
docker tag petclinic:multi localhost:8083/petclinic:latest
```

---

## 5. Push Image to Nexus

Push the image:

```bash
docker push localhost:8083/petclinic:latest
```

Verify by pulling the image:

```bash
docker pull localhost:8083/petclinic:latest
```

Expected output:

```text
Status: Image is up to date for localhost:8083/petclinic:latest
```

Also verify in Nexus UI:

```text
Browse → docker-hosted → petclinic
```

---

# Part 2: Upload Docker Image to AWS ECR

---

## 1. Install AWS CLI

For macOS:

```bash
brew install awscli
```

Verify AWS CLI installation:

```bash
aws --version
```

Configure AWS CLI:

```bash
aws configure
```

Provide the following details:

```text
AWS Access Key ID
AWS Secret Access Key
Default region name
Default output format
```

Example region used:

```text
eu-north-1
```

---

## 2. Create AWS ECR Repository

Create an ECR repository:

```bash
aws ecr create-repository \
  --repository-name spring-petclinic \
  --region <region>
```

Example:

```bash
aws ecr create-repository \
  --repository-name spring-petclinic \
  --region eu-north-1
```

---

## 3. Authenticate Docker to AWS ECR

Login Docker to ECR:

```bash
aws ecr get-login-password --region <region> \
| docker login --username AWS --password-stdin <account-id>.dkr.ecr.<region>.amazonaws.com
```

Example:

```bash
aws ecr get-login-password --region eu-north-1 \
| docker login --username AWS --password-stdin <account-id>.dkr.ecr.eu-north-1.amazonaws.com
```

Expected output:

```text
Login Succeeded
```

---

## 4. Tag Image for ECR

Tag basic image:

```bash
docker tag petclinic:basic <account-id>.dkr.ecr.<region>.amazonaws.com/spring-petclinic:latest
```

Tag multi-stage image:

```bash
docker tag petclinic:multi <account-id>.dkr.ecr.<region>.amazonaws.com/spring-petclinic:multi
```

Example:

```bash
docker tag petclinic:multi <account-id>.dkr.ecr.eu-north-1.amazonaws.com/spring-petclinic:multi
```

---

## 5. Push Image to ECR

Push latest image:

```bash
docker push <account-id>.dkr.ecr.<region>.amazonaws.com/spring-petclinic:latest
```

Push multi-stage image:

```bash
docker push <account-id>.dkr.ecr.<region>.amazonaws.com/spring-petclinic:multi
```

Verify in AWS Console:

```text
Amazon ECR → Private registry → Repositories → spring-petclinic → Images
```

---

# Part 3: Security Scan in AWS ECR

---

## 1. Enable Scan on Push

Enable scan on push:

```bash
aws ecr put-image-scanning-configuration \
  --repository-name spring-petclinic \
  --image-scanning-configuration scanOnPush=true \
  --region <region>
```

Example:

```bash
aws ecr put-image-scanning-configuration \
  --repository-name spring-petclinic \
  --image-scanning-configuration scanOnPush=true \
  --region eu-north-1
```

Expected response:

```json
{
  "repositoryName": "spring-petclinic",
  "imageScanningConfiguration": {
    "scanOnPush": true
  }
}
```

---

## 2. Trigger Image Scan Manually

If scan does not start automatically, run:

```bash
aws ecr start-image-scan \
  --repository-name spring-petclinic \
  --image-id imageTag=latest \
  --region <region>
```

Or scan using image digest:

```bash
aws ecr start-image-scan \
  --repository-name spring-petclinic \
  --image-id imageDigest=<image-digest> \
  --region <region>
```

---

## 3. Get Scan Report

Get scan findings using image tag:

```bash
aws ecr describe-image-scan-findings \
  --repository-name spring-petclinic \
  --image-id imageTag=latest \
  --region <region>
```

Get scan findings using image digest:

```bash
aws ecr describe-image-scan-findings \
  --repository-name spring-petclinic \
  --image-id imageDigest=<image-digest> \
  --region <region>
```

---

# Security Scan Analysis

The ECR security scan completed successfully.

Scan status:

```text
COMPLETE
```

Finding summary:

| Severity | Count |
|---|---:|
| Medium | 1 |

Detected vulnerability:

| Field | Value |
|---|---|
| CVE | CVE-2026-4878 |
| Severity | MEDIUM |
| Package | libcap2 |
| Installed Version | 2.44-1ubuntu0.22.04.2 |
| CVSS Score | 6.7 |
| Attack Vector | Local |
| Impact | Possible privilege escalation through TOCTOU race condition |

---

## Vulnerability Explanation

The vulnerability was found in the `libcap` package.

The issue is related to a Time-of-check-to-time-of-use race condition in the `cap_set_file()` function.

A local unprivileged user may exploit this issue if they have write access to a parent directory. This can allow capabilities to be added or removed from unintended executables.

---

## Risk Analysis

This vulnerability is marked as **Medium** because:

- It requires local access
- It has high attack complexity
- It needs user interaction
- It is not directly exploitable remotely
- The application itself is not directly exposed to this vulnerability in normal usage

However, it should still be fixed because Docker images should be regularly patched and rebuilt.

---

## Recommended Fixes

### 1. Pull Latest Base Image

```bash
docker pull eclipse-temurin:17-jre-jammy
```

### 2. Rebuild Image Without Cache

```bash
docker build --no-cache -f Dockerfile.multi -t petclinic:multi .
```

### 3. Retag Image

```bash
docker tag petclinic:multi <account-id>.dkr.ecr.<region>.amazonaws.com/spring-petclinic:multi
```

### 4. Push Updated Image

```bash
docker push <account-id>.dkr.ecr.<region>.amazonaws.com/spring-petclinic:multi
```

### 5. Rerun ECR Scan

```bash
aws ecr start-image-scan \
  --repository-name spring-petclinic \
  --image-id imageTag=multi \
  --region <region>
```

---

## Optional Improvement: Use Minimal Runtime Image

For better security, a smaller runtime image can be used.

Example:

```dockerfile
FROM eclipse-temurin:17-jre

WORKDIR /app

COPY --from=builder /build/target/spring-petclinic-*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

Another production-friendly option is a distroless image:

```dockerfile
FROM gcr.io/distroless/java17-debian12

WORKDIR /app

COPY --from=builder /build/target/spring-petclinic-*.jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "app.jar"]
```

---

# Useful Docker Commands

List Docker images:

```bash
docker images
```

List running containers:

```bash
docker ps
```

List all containers:

```bash
docker ps -a
```

View logs of application container:

```bash
docker logs petclinic-app
```

View logs of database container:

```bash
docker logs petclinic-db
```

Stop Docker Compose containers:

```bash
docker compose down
```

Rebuild Docker Compose containers:

```bash
docker compose up --build
```

Remove stopped containers:

```bash
docker container prune
```

Remove unused images:

```bash
docker image prune
```

Open shell inside application container:

```bash
docker exec -it petclinic-app sh
```

Open shell inside MySQL container:

```bash
docker exec -it petclinic-db bash
```

Inspect Docker network:

```bash
docker network ls
```

```bash
docker network inspect spring-petclinic_default
```

---

# Final Outcome

The practical task was completed successfully.

Completed items:

- Forked and cloned Spring Petclinic repository
- Built the application locally using Maven
- Created Dockerfile using pre-built JAR artifact
- Built and ran basic Docker image
- Created multi-stage Dockerfile
- Built and ran optimized multi-stage Docker image
- Created Docker Compose setup with:
  - Spring Petclinic application
  - MySQL database
- Passed database credentials using environment variables
- Verified application on:

```text
http://localhost:8080
```

- Created Docker hosted repository in Nexus
- Logged in to Nexus Docker Registry
- Tagged and pushed image to Nexus
- Pulled image from Nexus for verification
- Created AWS ECR repository
- Logged in to AWS ECR
- Tagged and pushed image to ECR
- Enabled ECR scan on push
- Retrieved ECR scan findings
- Analyzed vulnerability report

---

# Conclusion

This practical task provided hands-on experience with Docker and container-based deployment.

The implementation covered the complete Docker workflow:

1. Building a Spring Boot application
2. Creating Docker images
3. Optimizing images using multi-stage builds
4. Running multiple services using Docker Compose
5. Using private Docker registries
6. Uploading images to Nexus and AWS ECR
7. Performing container security scanning
8. Analyzing vulnerabilities and suggesting improvements

This workflow is useful in real-world DevOps and cloud deployment pipelines where applications are containerized, stored in registries, scanned for vulnerabilities, and deployed across environments.
