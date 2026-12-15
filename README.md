# Docker WordPress Project

A containerized WordPress website using Docker Compose and MySQL.

## Technologies Used
- Docker
- Docker Compose
- WordPress
- MySQL 8.0

## Features
- WordPress and MySQL containers
- Persistent Docker volumes
- Docker bridge networking
- Environment variables for credentials
- Automatic container restart

## Setup Instructions

1. Clone this repository.
2. Create your environment file:

   cp .env.example .env

3. Update credentials in `.env`.
4. Start the containers:

   docker compose up -d

5. Open http://localhost:8082

## Useful Commands

```bash
docker compose up -d
docker compose ps
docker compose logs
docker compose restart
docker compose down
