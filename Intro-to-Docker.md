# Working with Docker and Docker Compose

## Learning Objectives

After completing this chapter, you should be able to:

- Understand Docker and containerization concepts.
- Explain the difference between containers and virtual machines.
- Install Docker and Docker Compose.
- Build Docker images.
- Create and run Docker containers.
- Write Dockerfiles for web applications.
- Use Docker Compose to manage multi-container applications.
- Deploy Angular, Spring Boot, and MySQL using Docker Compose.
- Troubleshoot common Docker issues.
- Apply Docker best practices in production.

---

# Table of Contents

1. Introduction to Docker
2. Why Docker?
3. Virtual Machine vs Docker
4. Docker Architecture
5. Installing Docker
6. Installing Docker Compose
7. Docker Components
8. Docker Images
9. Docker Containers
10. Dockerfile
11. Building Images
12. Running Containers
13. Docker Networks
14. Docker Volumes
15. Environment Variables
16. Introduction to Docker Compose
17. docker-compose.yml
18. Multi-Container Applications
19. Angular + Spring Boot + MySQL Example
20. Common Docker Commands
21. Troubleshooting
22. Best Practices
23. Summary

---

# 1. Introduction to Docker

Docker is an open-source platform that packages an application together with all its dependencies into a **container**.

A container includes:

- Application
- Runtime
- Libraries
- Dependencies
- Configuration

This allows the application to run consistently across different environments.

---

# 2. Why Docker?

Without Docker:

```text
Developer PC

↓

Works

↓

Production Server

↓

Fails
```

Common problems:

- Different Java versions
- Different Node.js versions
- Missing libraries
- Different operating systems

---

With Docker:

```text
Developer

↓

Docker Image

↓

Docker Container

↓

Production

↓

Works Exactly the Same
```

Benefits:

- Consistent environments
- Easy deployment
- Faster development
- Better scalability

---

# 3. Virtual Machine vs Docker

## Virtual Machine

```text
Application

↓

Guest OS

↓

Hypervisor

↓

Host OS

↓

Hardware
```

Each VM has its own operating system.

---

## Docker

```text
Application

↓

Container

↓

Docker Engine

↓

Host OS

↓

Hardware
```

Containers share the host operating system.

---

## Comparison

| Feature | Virtual Machine | Docker |
|----------|----------------|---------|
| Startup Time | Minutes | Seconds |
| Memory Usage | High | Low |
| Performance | Lower | Near Native |
| Guest OS | Required | Not Required |
| Isolation | Strong | Lightweight |
| Portability | Good | Excellent |

---

# 4. Docker Architecture

```text
                Docker Client
                      │
                      ▼
               Docker Engine
                      │
       ┌──────────────┼──────────────┐
       ▼              ▼              ▼
    Container      Container      Container
```

Main components:

- Docker Client
- Docker Engine
- Docker Images
- Docker Containers
- Docker Registry

---

# 5. Installing Docker

## Ubuntu

Update packages:

```bash
sudo apt update
```

Install Docker:

```bash
sudo apt install docker.io -y
```

Enable Docker:

```bash
sudo systemctl enable docker
```

Start Docker:

```bash
sudo systemctl start docker
```

Verify installation:

```bash
docker --version
```

---

## macOS

Install Docker Desktop:

https://www.docker.com/products/docker-desktop/

Verify:

```bash
docker --version
```

---

## Windows

Download Docker Desktop.

Enable:

- WSL2
- Hyper-V

Verify:

```powershell
docker --version
```

---

# 6. Installing Docker Compose

Docker Compose is included with Docker Desktop.

Ubuntu:

```bash
docker compose version
```

Example output:

```text
Docker Compose version v2.40.1
```

---

# 7. Docker Components

## Docker Image

A read-only template used to create containers.

Examples:

- Ubuntu
- MySQL
- Nginx
- Redis

---

## Docker Container

A running instance of a Docker image.

Example:

```text
MySQL Image

↓

MySQL Container
```

---

## Docker Registry

Stores Docker images.

Examples:

- Docker Hub
- GitHub Container Registry (GHCR)
- Amazon ECR

---

# 8. Docker Images

Download an image:

```bash
docker pull nginx
```

List images:

```bash
docker images
```

Remove image:

```bash
docker rmi nginx
```

---

# 9. Docker Containers

Run Nginx:

```bash
docker run nginx
```

Run in detached mode:

```bash
docker run -d nginx
```

List running containers:

```bash
docker ps
```

List all containers:

```bash
docker ps -a
```

Stop container:

```bash
docker stop CONTAINER_ID
```

Remove container:

```bash
docker rm CONTAINER_ID
```

---

# 10. Dockerfile

Example:

```dockerfile
FROM nginx:latest

COPY . /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

Dockerfile instructions:

| Instruction | Description |
|-------------|-------------|
| FROM | Base image |
| COPY | Copy files |
| WORKDIR | Working directory |
| RUN | Execute command during build |
| EXPOSE | Open port |
| CMD | Default startup command |
| ENTRYPOINT | Main executable |
| ENV | Environment variables |

---

# 11. Building Images

Build image:

```bash
docker build -t mywebsite .
```

List images:

```bash
docker images
```

---

# 12. Running Containers

Example:

```bash
docker run -d \
-p 8080:80 \
--name mynginx \
nginx
```

Open:

```
http://localhost:8080
```

---

# 13. Docker Networks

Create network:

```bash
docker network create app-network
```

List networks:

```bash
docker network ls
```

Containers in the same network can communicate using container names.

---

# 14. Docker Volumes

Create volume:

```bash
docker volume create mysql-data
```

Use volume:

```bash
docker run -v mysql-data:/var/lib/mysql mysql
```

Benefits:

- Persistent storage
- Data survives container removal

---

# 15. Environment Variables

Example:

```bash
docker run \
-e MYSQL_ROOT_PASSWORD=password \
mysql
```

Inside Docker Compose:

```yaml
environment:
  MYSQL_ROOT_PASSWORD: password
```

---

# 16. Introduction to Docker Compose

Docker Compose manages multiple containers using one YAML file.

Instead of:

```bash
docker run ...

docker run ...

docker run ...
```

Use:

```bash
docker compose up
```

---

# 17. docker-compose.yml

Example:

```yaml
services:

  nginx:

    image: nginx

    ports:

      - "80:80"

  mysql:

    image: mysql

    environment:

      MYSQL_ROOT_PASSWORD: password
```

---

# 18. Multi-Container Applications

Example:

```text
                Browser
                    │
                    ▼
                 Nginx
                    │
        ┌───────────┴───────────┐
        ▼                       ▼
    Angular               Spring Boot
                                │
                                ▼
                             MySQL
```

Each service runs in its own container.

---

# 19. Angular + Spring Boot + MySQL Example

```yaml
version: '3.9'

services:

  angular:

    image: my-angular

    ports:

      - "4200:80"

  springboot:

    image: my-springboot

    ports:

      - "8080:8080"

    depends_on:

      - mysql

  mysql:

    image: mysql:8

    environment:

      MYSQL_ROOT_PASSWORD: password

      MYSQL_DATABASE: appdb

    volumes:

      - mysql-data:/var/lib/mysql

volumes:

  mysql-data:
```

Start application:

```bash
docker compose up -d
```

Stop:

```bash
docker compose down
```

---

# 20. Common Docker Commands

Check version:

```bash
docker --version
```

List images:

```bash
docker images
```

List running containers:

```bash
docker ps
```

Build image:

```bash
docker build -t myapp .
```

Run container:

```bash
docker run myapp
```

View logs:

```bash
docker logs CONTAINER_ID
```

Execute command:

```bash
docker exec -it CONTAINER_ID bash
```

Stop container:

```bash
docker stop CONTAINER_ID
```

Remove container:

```bash
docker rm CONTAINER_ID
```

Remove image:

```bash
docker rmi IMAGE_ID
```

---

# 21. Common Troubleshooting

## Port Already in Use

Error:

```text
Bind for 0.0.0.0:8080 failed
```

Check:

```bash
lsof -i :8080
```

---

## Container Exits Immediately

Check logs:

```bash
docker logs CONTAINER_ID
```

---

## Image Not Found

Pull image:

```bash
docker pull IMAGE_NAME
```

---

## Permission Denied

Linux:

```bash
sudo usermod -aG docker $USER
```

Logout and login again.

---

## Volume Not Persisting

Verify volume:

```bash
docker volume ls
```

Inspect:

```bash
docker volume inspect mysql-data
```

---

# 22. Best Practices

✔ Use official images whenever possible.

---

✔ Keep images small.

Example:

```dockerfile
FROM eclipse-temurin:21-jre-alpine
```

---

✔ Use multi-stage builds.

---

✔ Do not store secrets inside images.

Use:

- Environment variables
- Docker Secrets
- Secret management tools

---

✔ Use named volumes for databases.

---

✔ Keep one main process per container.

---

✔ Use `.dockerignore` to reduce image size.

Example:

```text
.git
node_modules
target
logs
```

---

✔ Pin image versions.

Good:

```yaml
image: mysql:8.4
```

Avoid:

```yaml
image: latest
```

---

✔ Monitor container logs.

```bash
docker logs CONTAINER_ID
```

---

# 23. Summary

Docker enables applications to run consistently across development, testing, and production environments by packaging them into lightweight containers.

Key concepts covered:

- Docker architecture
- Images
- Containers
- Dockerfile
- Networks
- Volumes
- Environment variables
- Docker Compose
- Multi-container applications
- Angular + Spring Boot + MySQL deployment
- Common commands
- Troubleshooting
- Best practices

Docker and Docker Compose are fundamental technologies for modern DevOps workflows and are commonly used with Nginx, Kubernetes, CI/CD pipelines, and cloud platforms to deploy scalable web applications.