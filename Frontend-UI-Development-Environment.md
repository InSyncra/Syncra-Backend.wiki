# Syncra-Backend v1.2.2 Provides A Development Environment for Frontend

This setup allows you to run the backend API locally with your own PostgreSQL database instance, without needing access to the backend repository.

## Prerequisites

- Docker and Docker Compose installed on your machine
- Git

## Setup Instructions

1. Start the backend and database:
   ```bash
   docker compose up -d
   ```

2. The backend API will be available at `http://localhost:8000`

3. The PostgreSQL database will be available at:
   - Host: `localhost`
   - Port: `5432`
   - Username: `syncra`
   - Password: `test`
   - Database: `syncra_dev`

## Usage

- All data will be persisted in a Docker volume between restarts
- If you need to reset the database:
  ```bash
  docker compose down -v
  docker compose up -d
  ```

## Troubleshooting

- **Database connection issues**: Ensure no other service is using port 5432
- **Backend not starting**: Check logs with `docker compose logs backend`

## Updating

When a new backend version is available, it will be updated in your repo.