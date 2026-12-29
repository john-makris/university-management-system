# FlexUMS — Local Installation Guide

Run the University Management System locally using Docker Compose. This guide is intended for developers, recruiters and anyone wishing to explore the original undergraduate thesis application in an isolated environment.

## 1. Prerequisites

Install Git and Docker with the Docker Compose plugin (or Docker Desktop). Ensure Docker is running and that you have internet access for the initial download and build.

```bash
git --version
docker --version
docker compose version
```

Java, Maven, Node.js, Angular and MySQL do not need to be installed separately on the host.

## 2. Clone the repository

```bash
git clone --recurse-submodules https://github.com/john-makris/university-management-system.git
cd university-management-system
```

If you have already cloned the repository without its submodules, run the following from the repository root:

```bash
git submodule update --init --recursive
```

The submodules reference specific revisions of the backend and frontend repositories.

## 3. Configure the environment

From the repository root, copy the example configuration:

```bash
cp .env.example .env
```

On Windows PowerShell, use `Copy-Item .env.example .env` instead.

The example contains local-only database settings. You can edit `.env` before the first startup. The default frontend port is `8080`; change `FRONTEND_PORT` if that port is already in use. Keep `.env` out of version control and do not reuse real credentials.

## 4. Build and start FlexUMS

```bash
docker compose config --quiet
docker compose up -d --build
```

The first startup may take several minutes. Compose builds the Spring Boot backend and Angular frontend using their existing Dockerfiles, starts MySQL 8.4.6 and connects the services through a dedicated Docker network. Nginx serves the frontend and proxies API requests to the backend.

## 5. Verify the installation

```bash
docker compose ps -a
```

The `mysql` service should be running and healthy. The `spring-backend` and `angular-frontend` services should be running. A running container does not necessarily mean the application has finished initializing.

```bash
docker compose logs --tail=80 spring-backend
```

Wait until the backend has started and completed its initial database setup. On a new database, the application creates its schema, roles and initial administrator account automatically. No separate SQL import is required.

## 6. Open the application

Visit [http://localhost:8080](http://localhost:8080) in your browser. If you changed `FRONTEND_PORT`, use the configured port instead.

The frontend is bound to the local loopback interface. The database and backend ports are not published to the host. This setup does not require the public demo's access gateway.

## 7. Initial administrator login

During the first startup, FlexUMS automatically creates
the initial administrator account.

Sign in using the following default local credentials:

| Field | Value |
| --- | --- |
| Username | `admin` |
| Password | `1234567890` |

No manual account registration or SQL import is required.

Once signed in as Administrator, you can:

- Create schools and departments.
- Register students using the provided sample Excel files.
- Create Teacher and Secretary accounts.
- Create courses and course schedules.
- Prepare the academic environment for exploring the application.

**Note:** These credentials are intended exclusively for
the isolated local installation and must not be used
for an internet-facing deployment.

## 8. Sample data

See the [sample data guide](../sample-data/README.md) for the Excel files used to register students and populate a course schedule. The files are not imported automatically. Prepare the required schools and departments before importing student records.

## 9. Stop and restart

Stop and remove the containers while retaining the database volume:

```bash
docker compose down
```

Start the application again:

```bash
docker compose up -d
```

The named MySQL volume retains the database across container recreation. To stop temporarily without removing containers, use `docker compose stop`, followed by `docker compose start`.

## 10. Reset the local environment

**Warning: the following command permanently deletes the local database volume and its contents.** Use it only when you intentionally want to discard all local application data.

```bash
docker compose down -v
docker compose up -d --build
```

The application will initialize a new database on startup. Changing database initialization settings in `.env` does not automatically update accounts in an existing MySQL volume.

## 11. Troubleshooting

| Symptom | Suggested action |
| --- | --- |
| Docker is unavailable | Start Docker and verify `docker compose version`. |
| Build context is missing | Run `git submodule update --init --recursive`. |
| Port is already allocated | Change `FRONTEND_PORT` in `.env` and run `docker compose up -d` again. |
| Login page or API is temporarily unavailable | Allow the backend to finish starting and inspect its logs. |
| Database connection fails | Check `docker compose ps -a`, the MySQL logs and the local database settings. |
| Build fails | Check internet connectivity and inspect the build output for the failing stage. |

Useful diagnostic commands:

```bash
docker compose logs --tail=80 mysql
docker compose logs --tail=80 spring-backend
docker compose logs --tail=80 angular-frontend
```

Remove any sensitive information before sharing logs.

## 12. Explore FlexUMS

Return to the [project overview](../README.md) for application documentation and demonstration resources.

## 13. Validation and scope

The local setup has been tested by the project author on Linux (AMD64), including initial database creation, administrator authentication and persistence after container recreation. Other operating systems and architectures have not been validated with this Compose configuration.

This setup preserves the original thesis application's technology stack, including legacy dependencies and embedded bootstrap/authentication configuration. It is intended for isolated local evaluation with test data, not production use or exposure to the public internet. The build skips backend tests; successful startup does not constitute a complete automated test suite.
