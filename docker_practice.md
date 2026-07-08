# Docker Practice Notes

# 1. Docker Image
# Image is a blueprint/template used to create containers.

# Build an image
docker build -t myapp .

# View images
docker images

-----------------------------------------------------

# 2. Docker Container
# A running instance of an image.

# Run container
docker run myapp

# Show running containers
docker ps

# Show all containers
docker ps -a

-----------------------------------------------------

# 3. Dockerfile
# Instructions to build an image.

FROM python:3.12

WORKDIR /app

COPY . .

RUN pip install -r requirements.txt

CMD ["python", "main.py"]

-----------------------------------------------------

# 4. Docker Engine
# Docker service that runs containers.

sudo systemctl status docker

-----------------------------------------------------

# 5. Docker CLI
# Docker command line.

docker images

docker ps

docker stop <container_id>

docker rm <container_id>

docker logs <container_id>

-----------------------------------------------------

# 6. Docker Hub
# Download images from Docker Hub.

docker pull python:3.12

docker pull redis

docker pull postgres

-----------------------------------------------------

# 7. Docker Volume
# Persistent storage.

docker volume create my_volume

docker volume ls

-----------------------------------------------------

# 8. Docker Network
# Communication between containers.

docker network create mynetwork

docker network ls

-----------------------------------------------------

# 9. Bind Mount
# Share local folder with container.

docker run -v $(pwd):/app myapp

-----------------------------------------------------

# 10. Port Mapping
# Host Port : Container Port

docker run -p 8000:8000 myapp

-----------------------------------------------------

# 11. Layer
# Every Dockerfile instruction creates a layer.

FROM python:3.12
COPY . .
RUN pip install -r requirements.txt

-----------------------------------------------------

# 12. Tag
# Version of image.

docker pull python:3.12

docker pull python:latest

-----------------------------------------------------

# 13. Base Image
# Starting image.

FROM python:3.12

-----------------------------------------------------

# 14. ENTRYPOINT
# Executed when container starts.

ENTRYPOINT ["python"]

-----------------------------------------------------

# 15. CMD
# Default command.

CMD ["main.py"]

-----------------------------------------------------

# 16. Build Context
# Current folder used during build.

docker build .

-----------------------------------------------------

# 17. Multi-stage Build

FROM python:3.12 AS builder

WORKDIR /app

COPY . .

RUN pip install -r requirements.txt

FROM python:3.12-slim

WORKDIR /app

COPY --from=builder /app /app

CMD ["python", "main.py"]

-----------------------------------------------------

# 18. .dockerignore
# Ignore unnecessary files.

venv/
.git/
__pycache__/
.env

-----------------------------------------------------

# 19. Docker Compose

docker-compose.yml

version: "3.9"

services:

  app:
    image: myapp
    ports:
      - "8000:8000"

-----------------------------------------------------

# Start compose

docker compose up

# Stop compose

docker compose down

-----------------------------------------------------

# 20. Registry
# Store Docker images.

Docker Hub

GitHub Container Registry

AWS ECR

Azure Container Registry

-----------------------------------------------------

# Useful Commands

docker --version

docker images

docker ps

docker ps -a

docker build -t myapp .

docker run -p 8000:8000 myapp

docker stop <container_id>

docker rm <container_id>

docker logs <container_id>

docker exec -it <container_id> bash

docker compose up

docker compose down