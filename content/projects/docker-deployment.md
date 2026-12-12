---
title: "Docker Deployment"
date: 2026-12-11
description: "One command builds and starts nginx, php, and mysql for the API"
draft: false
---

In Project 1, I set up NGINX, PHP, and MySQL by hand. In Project 2, they run in three Docker containers
started by one script.

## Three Containers

```
Browser :8000 -> nginx :80 -> php (PHP-FPM) :9000 -> mysql :3306
```

- `nginx`: web server on port 8000
- `php`: PHP 8.4-FPM running Laravel 13
- `mysql`: MySQL 8.0, data kept in the `mysql-data` volume (php waits until it is healthy)

## Run It

Needs Docker Desktop (Windows: WSL2).

```bash
cd code
bash setup.sh
```

## What setup.sh Does

1. Checks that Docker is running.
2. Copies `env.example` to `.env`.
3. Builds the images and creates the Laravel project in `code/laravel/`.
4. Writes the Laravel `.env` (`DB_*` match `MYSQL_*`), installs packages, generates the app key, and installs Sanctum.
5. Copies my files from `api-src/`.
6. Starts the three containers and waits until they are healthy.
7. Runs the migrations and seeders.
8. Prints the API URL.

It stops on the first error and can be run again.

## Check It

```bash
docker compose ps
curl -H "Accept: application/json" http://localhost:8000/api/projects
```

![docker compose ps and an API response](/images/docker-compose-ps.png)
