# tirreno

A Docker Compose deployment of [tirreno](https://www.tirreno.com/), an open-source security framework for event tracking, risk scoring, and threat detection. This stack runs the tirreno web application and API alongside PostgreSQL 15.

## Services

| Service | Image | Purpose | Exposure |
| --- | --- | --- | --- |
| `tirreno-app` | `tirreno/tirreno:latest` | Web dashboard and API | Host port `8585` to container port `80` |
| `tirreno-db` | `postgres:15` | Application database | Private Compose network only |

The application waits for PostgreSQL to pass its health check before starting. Configuration, logs, and database data persist in Docker named volumes.

On the homelab this stack is **not currently deployed** — no Dockhand stack and no public
vhost; it is kept as a repo for on-demand use on the LAN (`http://<host>:8585`). When deployed,
the pattern is a Dockhand git stack with `secret` in the Dockhand env store.

## Architecture

```
LAN client ──> <host>:8585 ──> tirreno-app:80 ──postgres://tirreno:<secret>──> tirreno-db:5432
                                (tirreno-network, private bridge)
Volumes: tirreno-config -> /var/www/html/config/local
         tirreno-logs   -> /var/www/html/assets/logs
         tirreno-db     -> /var/lib/postgresql/data
```

`depends_on: condition: service_healthy` gates the app on `pg_isready`. Only the app publishes a
port; Postgres stays on the private network.

## Prerequisites

- Docker Engine with Docker Compose v2
- Port `8585` available on the Docker host

## Quick start

1. Clone the repository:

   ```bash
   git clone https://gitea.miikonet.net/miikonet/tirreno.git
   cd tirreno
   ```

2. Set a strong PostgreSQL password in `.env` (copy from `.env.example`):

   ```dotenv
   secret=replace-with-a-long-random-password
   ```

   Use letters, numbers, or other URL-safe characters without spaces. The value is interpolated into the application's PostgreSQL connection URL. To generate a suitable value with OpenSSL:

   ```bash
   openssl rand -hex 32
   ```

   Do not commit the real password or publish Compose output containing it.

   The committed compose file (matches the repo exactly):

   ```yaml
   # tirreno with PostgreSQL
   #
   # Signup via http://localhost:8585/signup

   services:
     tirreno-app:
       hostname: tirreno
       image: tirreno/tirreno:latest
       pull_policy: always
       ports:
         - "8585:80"
       environment:
         DATABASE_URL: "postgres://tirreno:${secret}@tirreno-db:5432/tirreno"
         SITE: "localhost:8585"
         FORCE_HTTPS: "false"
         ServerName: tirreno
       volumes:
         - tirreno-config:/var/www/html/config/local
         - tirreno-logs:/var/www/html/assets/logs
       networks:
         - tirreno-network
       depends_on:
           tirreno-db:
               condition: service_healthy

     tirreno-db:
       image: postgres:15
       environment:
         POSTGRES_DB: tirreno
         POSTGRES_USER: tirreno
         POSTGRES_PASSWORD: $secret
       volumes:
         - tirreno-db:/var/lib/postgresql/data
       networks:
         - tirreno-network
       healthcheck:
         test: ["CMD-SHELL", "pg_isready -h 127.0.0.1 -U \"$${POSTGRES_USER}\" -d \"$${POSTGRES_DB}\""]
         interval: 2s
         timeout: 3s
         retries: 10
         start_period: 30s

   networks:
     tirreno-network:

   volumes:
     tirreno-config:
     tirreno-logs:
     tirreno-db:
   ```

3. Pull the images and start the stack:

   ```bash
   docker compose pull
   docker compose up -d --wait
   docker compose ps
   ```

4. Open [http://localhost:8585/signup](http://localhost:8585/signup) and create the initial account. After signing up, use [http://localhost:8585](http://localhost:8585) to access the dashboard.

When deploying on a remote host, replace `localhost` with that host's address. The Compose file publishes port `8585` on all host interfaces, so use firewall rules to restrict access as appropriate.

## Configuration

The Compose file supplies these application settings:

| Setting | Default | Description |
| --- | --- | --- |
| `secret` | None; required | PostgreSQL password, shared by the application and database |
| `DATABASE_URL` | `postgres://tirreno:${secret}@tirreno-db:5432/tirreno` | Application database connection |
| `SITE` | `localhost:8585` | Public host and port used by the application |
| `FORCE_HTTPS` | `false` | Allows local setup over plain HTTP |

For a public deployment, place the application behind a TLS-enabled reverse proxy, set `SITE` to its public hostname, enable `FORCE_HTTPS`, and avoid exposing port `8585` directly to the internet. Complete the initial signup promptly so the registration page is not left open to untrusted users.

The application image uses the `latest` tag and has `pull_policy: always`, so recreating it may retrieve a newer release. Review application release notes and back up data before updating.

## Persistent data

Compose creates three managed volumes. Their actual names normally include the Compose project name as a prefix.

| Volume | Container path | Contents |
| --- | --- | --- |
| `tirreno-config` | `/var/www/html/config/local` | Application configuration |
| `tirreno-logs` | `/var/www/html/assets/logs` | Application logs |
| `tirreno-db` | `/var/lib/postgresql/data` | PostgreSQL database files |

`docker compose down` preserves these volumes. **Do not run `docker compose down -v` unless you intend to delete all application and database data.**

Back up all three volumes and test the restore procedure. Stop the stack before copying live database files, or use PostgreSQL-aware backup tools such as `pg_dump`. Keep backups separate from the Docker host.

### Changing the database password

Changing `secret` after the database volume has been initialized does not automatically change the existing PostgreSQL role password. Update the password in PostgreSQL as well, then recreate the application container with the new connection URL. For a fresh deployment, set the final password before the first startup.

## Routine operations

```bash
# Show container and database health status
docker compose ps

# Follow logs for the whole stack
docker compose logs -f --tail=100

# Follow logs for one service
docker compose logs -f --tail=100 tirreno-app
docker compose logs -f --tail=100 tirreno-db

# Restart the application
docker compose restart tirreno-app

# Stop containers while preserving data
docker compose stop

# Start existing containers
docker compose start

# Remove containers and the private network while preserving volumes
docker compose down
```

## Updates

Back up the persistent data before upgrading, then run:

```bash
docker compose pull
docker compose up -d
docker compose ps
```

Check the application logs and verify dashboard and API functionality after the update. Database migrations may prevent rolling back to an older application release without also restoring a compatible backup.

## Troubleshooting

### The application cannot connect to PostgreSQL

Check database health and logs:

```bash
docker compose ps
docker compose logs --tail=200 tirreno-db
docker compose logs --tail=200 tirreno-app
```

Confirm that `secret` is set. If the password changed after the first startup, ensure the existing PostgreSQL role was updated too.

### Port `8585` is already in use

Change the host-side mapping in `compose.yaml`, for example:

```yaml
ports:
  - "9085:80"
```

Then update `SITE` to `localhost:9085` for local use and recreate the stack with `docker compose up -d`.

### Validate the Compose configuration

```bash
docker compose config --quiet
```

Use `docker compose config` without `--quiet` only in a trusted terminal: the resolved output includes the database connection URL and password.

## Additional resources

- [tirreno documentation](https://www.tirreno.com/devs/)
- [tirreno website](https://www.tirreno.com/)

## License

This repository is licensed under the [GNU General Public License v3.0](LICENSE).
