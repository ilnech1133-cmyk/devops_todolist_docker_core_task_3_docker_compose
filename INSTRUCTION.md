# ToDo App with Docker Compose

## Requirements

- Docker
- Docker Compose
## Build and start the application

Run the following command from the project directory:

```bash
docker compose up -d --build
```

## Check container status

```bash
docker compose ps
```

## View container logs

```bash
docker compose logs
```
## Stop and remove containers

```bash
docker compose down
```

## Start the application again

```bash
docker compose up -d
```

MySQL data is stored in the persistent db-data volume
and remains available after container removal.