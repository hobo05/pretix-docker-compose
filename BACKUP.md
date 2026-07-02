# Pretix Data Backup and Restore Guide (Docker Compose Local Dev)

This guide provides a quick reference for backing up and restoring your local development **pretix** data, including 
the PostgreSQL database and the Docker-managed named data volume (`pretix-docker-compose_pretix_data`).

---

## 1. Backing Up Data

Run these commands from the host directory where you want to save the backup files.

### Backup PostgreSQL Database
Extracts a custom-format compressed binary dump of the database using a temporary container.
```bash
docker run --rm \
  -e PGPASSWORD="pretix" \
  -v "$(pwd)":/backup \
  postgres:18-alpine3.23 \
  pg_dump -h host.docker.internal -U pretix -F c -d pretix -f /backup/pretix_postgres_backup.dump
```

### Backup Named Data Volume
Archives all media files, uploads, and keys from the Docker volume into a .tar archive.

```bash
docker run --rm \
-v pretix-docker-compose_pretix_data:/volume-data \
-v "$(pwd)":/backup \
alpine tar cvf /backup/pretix_data_backup.tar -C /volume-data .
```

## 2. Restoring Data

Run these commands from the directory containing your backup files to restore your local environment.

### Recreate Volume (If Missing)

Ensure the target Docker named volume exists before attempting to restore

```bash
docker volume create pretix-docker-compose_pretix_data
```

### Restore Named Data Volume

Extracts the archived files back into the Docker-managed named data volume

```bash
docker run --rm \
-v pretix-docker-compose_pretix_data:/volume-data \
-v "$(pwd)":/backup \
alpine tar xvf /backup/pretix_data_backup.tar -C /volume-data
```

### Restore PostgreSQL Database

Restores the database schema and contents into your running containerized Postgres instance

```bash
docker run --rm -it \
  -v "$(pwd)":/backup \
  -e PGPASSWORD="pretix" \
  postgres:18-alpine3.23 \
  pg_restore -h host.docker.internal -p 5433 -U pretix -d pretix -v /backup/pretix_postgres_backup.dump
```