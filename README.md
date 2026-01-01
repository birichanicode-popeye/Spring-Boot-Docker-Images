
# Spring Boot Docker Images Guide

This guide explains how to **build, run, and deploy Spring Boot applications using Docker**, including best practices for layered images, Maven integration, and publishing to Docker Hub.

---

## 1. Introduction

Dockerizing Spring Boot applications allows you to package your app along with all its dependencies, runtime, and environment into a lightweight, portable container. This ensures consistent behavior across environments (development, staging, production) and simplifies deployment on Kubernetes, cloud platforms, or local machines.

---

## 2. Setting the Development Environment

Before building Docker images, ensure your development environment is properly configured:

- **Java JDK:** Match the version with your Spring Boot project.  
- **Maven/Gradle:** To build your Spring Boot JAR or WAR.  
- **Docker Engine:** Installed and running locally.  
- **IDE (optional):** IntelliJ, VS Code, or Eclipse for writing Dockerfiles.  

Environment variables like `SPRING_PROFILES_ACTIVE=dev` can be set to control app behavior in development.

---

## 3. Introduction to Docker Images

A **Docker image** is a read-only template that contains:

- Base OS (e.g., Alpine Linux, OpenJDK)  
- Application code and dependencies  
- Environment configuration  
- Command to run the application  

Containers are **runtime instances** of Docker images. Images are **layered**, and each instruction in a Dockerfile creates a new layer. Layers are cached, speeding up rebuilds and reducing size.

---

## 4. Creating a Dockerfile for Spring Boot

A simple Dockerfile for a Spring Boot JAR:

```dockerfile
# Base image with JDK
FROM openjdk:17-jdk-alpine

# Set working directory inside container
WORKDIR /app

# Copy the Spring Boot JAR
COPY target/myapp.jar app.jar

# Expose the port Spring Boot runs on
EXPOSE 8080

# Run the JAR when the container starts
ENTRYPOINT ["java","-jar","app.jar"]
````

---

## 5. Building and Running the Docker Image

**Step 1: Build the JAR with Maven**

```bash
mvn clean package -DskipTests
```

**Step 2: Build the Docker image**

```bash
docker build -t myapp:1.0 .
```

**Step 3: Run the Docker container**

```bash
docker run -p 8080:8080 myapp:1.0
```

* Maps container port 8080 to host port 8080.

---

## 6. Building a Layered Image

Layered images improve build speed and reduce size:

```dockerfile
FROM openjdk:17-jdk-alpine

WORKDIR /app

# Copy Maven dependencies first to leverage cache
COPY pom.xml .
RUN mkdir target && mvn dependency:go-offline

# Copy source code and build JAR
COPY src ./src
COPY target/myapp.jar app.jar

EXPOSE 8080
ENTRYPOINT ["java","-jar","app.jar"]
```

**Benefits:**

* Only changed layers rebuild
* Faster incremental builds
* Smaller final image if base and dependencies are cached

---

## 7. Maven and Docker Integration

* Use Maven to produce the Spring Boot executable JAR:

```bash
mvn clean package -DskipTests
```

* Optional: Integrate Docker build with Maven using plugins like:

  * `spotify/dockerfile-maven`
  * `fabric8/docker-maven-plugin`

---

## 8. Publishing to Docker Hub

Docker Hub is a **registry to store and share Docker images**.

**Steps to push your Spring Boot image:**

1. **Login to Docker Hub**

```bash
docker login
```

2. **Tag your image**

```bash
docker tag myapp:1.0 yourusername/myapp:1.0
```

3. **Push the image**

```bash
docker push yourusername/myapp:1.0
```

Your image is now publicly available for deployment.

---

## References

* [Docker Official Docs](https://docs.docker.com/)
* [Spring Boot Logging & Packaging](https://docs.spring.io/spring-boot/docs/current/reference/html/features.html)
* [Stack Overflow: Docker Best Practices](https://stackoverflow.com/questions/38488495/docker-logging-best-practices)

```

---

