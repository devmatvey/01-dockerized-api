# Dockerized FastAPI Application

## Overview

A simple DevOps portfolio project demonstrating application containerization, deployment, and automated health monitoring using Docker and FastAPI.

## Tech Stack

- Python 3.14
- FastAPI
- Uvicorn
- Docker
- Docker Compose
- Git

## Features

- Containerized REST API
- Optimized Docker layer caching
- Container network isolation and port mapping
- Automated health checks
- Container logging and resource monitoring
- Pinned Python dependencies
- Declarative deployment with Docker Compose
- Automatic container restart policy

## Quick Start

### Requirements

- Docker
- Docker Compose

### Deployment

Run the following command from the project directory:

```
docker compose up -d --build
```

Check the container status:

```
docker compose ps
```

View application logs:

```
docker compose logs -f
```

Stop and remove the project containers:

```
docker compose down
```

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | / | Welcome message |
| GET | /health | Application health status |
| GET | /docs | Interactive API documentation |

Base URL: http://localhost:8002

## Health Monitoring

The Docker HEALTHCHECK instruction automatically monitors application availability.

- Check interval: 30 seconds
- Timeout: 5 seconds
- Retries: 3
- Endpoint: /health

## Project Structure

```
01-dockerized-api/
├── app/
│   └── main.py
├── Dockerfile
├── compose.yaml
├── requirements.txt
├── .dockerignore
├── .gitignore
└── README.md
```

## Learning Outcomes

This project demonstrates practical knowledge of Docker images, container lifecycle management, networking, dependency management, health monitoring, and reproducible application deployment.