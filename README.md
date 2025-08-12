# El Fan Architecture Website - Docker Setup

This directory contains the El Fan architecture website containerized with Docker.

## Files Structure

```
elfan/
├── index.html              # Original website
├── claudetailwind.html     # Tailwind CSS version
├── elfan.png              # Logo image
├── bg.jpg                 # Background image
├── Dockerfile             # Docker configuration
├── docker-compose.yml     # Docker Compose setup
├── nginx.conf             # Nginx server configuration
├── .dockerignore          # Docker ignore file
└── README.md              # This file
```

## Quick Start

### Option 1: Using Docker Compose (Recommended)

```bash
# Build and start the container
docker-compose up -d

# View logs
docker-compose logs -f

# Stop the container
docker-compose down
```

### Option 2: Using Docker directly

```bash
# Build the image
docker build -t elfan-website .

# Run the container
docker run -d -p 3000:80 --name elfan-site elfan-website

# Stop and remove
docker stop elfan-site
docker rm elfan-site
```

## Access the Website

Once running, visit:

- **Main site**: http://localhost:3000
- **Tailwind version**: http://localhost:3000/claudetailwind.html

## Features

- ✅ **Nginx** web server for optimal performance
- ✅ **Gzip compression** for faster loading
- ✅ **Security headers** for protection
- ✅ **Static asset caching** for better performance
- ✅ **Alpine Linux** base for smaller image size
- ✅ **Production-ready** configuration

## Development

To modify the website:

1. Edit the HTML files
2. Rebuild the Docker image: `docker-compose up --build`

## Production Deployment

For production, you might want to:

1. Use a reverse proxy (like Traefik or nginx-proxy)
2. Add SSL/TLS certificates
3. Configure domain name
4. Set up monitoring and logging

## Image Details

- **Base Image**: `nginx:alpine` (~23MB)
- **Final Size**: ~25MB (with website files)
- **Port**: 80 (mapped to 3000 on host)
- **Architecture**: Multi-platform (amd64, arm64)

## Commands Reference

```bash
# View running containers
docker ps

# View logs
docker logs elfan-architecture-site

# Enter container shell
docker exec -it elfan-architecture-site sh

# Remove all stopped containers
docker container prune

# Remove unused images
docker image prune
```
