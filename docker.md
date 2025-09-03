# Docker Cheatsheet

A comprehensive guide to Docker commands, best practices, and common patterns.

## Basic Concepts

- **Image**: A read-only template with instructions for creating a container
- **Container**: A runnable instance of an image
- **Dockerfile**: A text file with instructions to build an image
- **Registry**: A repository for Docker images (e.g., Docker Hub)

## Installation

```bash
# macOS (using Homebrew)
brew install docker

# Ubuntu
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io

# Windows
# Download Docker Desktop from https://www.docker.com/products/docker-desktop
```

## Basic Commands

### Images

```bash
# List images
docker images

# Pull an image
docker pull ubuntu:latest

# Remove an image
docker rmi ubuntu:latest

# Remove all unused images
docker image prune -a

# Build an image
docker build -t myapp:1.0 .
```

### Containers

```bash
# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# Run a container
docker run ubuntu:latest

# Run with interactive terminal
docker run -it ubuntu:latest /bin/bash

# Run in detached mode
docker run -d nginx:latest

# Stop a container
docker stop container_id

# Remove a container
docker rm container_id

# Remove all stopped containers
docker container prune
```

### Port Mapping

```bash
# Map container port to host port
docker run -p 8080:80 nginx:latest

# Map multiple ports
docker run -p 8080:80 -p 3000:3000 myapp:latest
```

### Volume Management

```bash
# Create a volume
docker volume create myvolume

# List volumes
docker volume ls

# Remove a volume
docker volume rm myvolume

# Mount a volume
docker run -v myvolume:/app/data myapp:latest

# Mount a host directory
docker run -v /host/path:/container/path myapp:latest
```

## Dockerfile Examples

### Basic Node.js Application

```dockerfile
# Use Node.js base image
FROM node:18-alpine

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy application code
COPY . .

# Expose port
EXPOSE 3000

# Start application
CMD ["npm", "start"]
```

### Python Application

```dockerfile
# Use Python base image
FROM python:3.9-slim

# Set working directory
WORKDIR /app

# Copy requirements file
COPY requirements.txt .

# Install dependencies
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Expose port
EXPOSE 8000

# Start application
CMD ["python", "app.py"]
```

## Docker Compose

### Basic docker-compose.yml

```yaml
version: '3.8'

services:
  web:
    build: .
    ports:
      - "8080:80"
    volumes:
      - .:/app
    depends_on:
      - db

  db:
    image: postgres:13
    environment:
      POSTGRES_DB: mydb
      POSTGRES_USER: user
      POSTGRES_PASSWORD: password
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

### Docker Compose Commands

```bash
# Start services
docker-compose up

# Start in detached mode
docker-compose up -d

# Stop services
docker-compose down

# View logs
docker-compose logs

# Rebuild services
docker-compose build
```

## Networking

```bash
# Create a network
docker network create mynetwork

# List networks
docker network ls

# Connect container to network
docker network connect mynetwork container_id

# Inspect network
docker network inspect mynetwork
```

## Best Practices

1. **Use Official Images**
   - Prefer official images from Docker Hub
   - Specify exact versions, not latest

2. **Optimize Image Size**
   - Use multi-stage builds
   - Remove unnecessary files
   - Use .dockerignore

3. **Security**
   - Don't run containers as root
   - Scan images for vulnerabilities
   - Use secrets for sensitive data

4. **Performance**
   - Use appropriate base images
   - Implement proper caching
   - Optimize layer ordering

## Common Patterns

### Multi-stage Build

```dockerfile
# Build stage
FROM node:18-alpine AS builder
WORKDIR /app
COPY . .
RUN npm install && npm run build

# Production stage
FROM nginx:alpine
COPY --from=builder /app/build /usr/share/nginx/html
```

### Health Checks

```dockerfile
# Add health check
HEALTHCHECK --interval=30s --timeout=3s \
  CMD curl -f http://localhost/ || exit 1
```

### Environment Variables

```dockerfile
# Set environment variables
ENV NODE_ENV=production
ENV PORT=3000

# Use in docker-compose.yml
environment:
  - NODE_ENV=production
  - PORT=3000
```

## Troubleshooting

```bash
# View container logs
docker logs container_id

# Execute command in running container
docker exec -it container_id /bin/bash

# Inspect container
docker inspect container_id

# View resource usage
docker stats
```

## Useful Commands

```bash
# Clean up unused resources
docker system prune

# View disk usage
docker system df

# Copy files to/from container
docker cp container_id:/path/to/file /host/path
docker cp /host/path container_id:/path/to/file

# Save/load images
docker save -o image.tar image_name
docker load -i image.tar
```

## Development Workflow

1. **Local Development**
   ```bash
   # Build and run
   docker build -t myapp:dev .
   docker run -p 3000:3000 -v $(pwd):/app myapp:dev
   ```

2. **Testing**
   ```bash
   # Run tests in container
   docker run myapp:test npm test
   ```

3. **Production**
   ```bash
   # Build production image
   docker build -t myapp:prod .
   
   # Run in production
   docker run -d -p 80:3000 myapp:prod
   ``` 