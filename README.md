# Private Docker Repository with Sonatype Nexus

A hands-on lab demonstrating private Docker image storage, registry authentication, publishing, and retrieval using Sonatype Nexus Repository Manager Community Edition.

This experiment was completed locally with Docker Desktop and Ubuntu on WSL; GitHub Codespaces was not required.

## Lab environment

| Component | Details |
|---|---|
| Host | Windows 11 + Ubuntu on WSL |
| Container runtime | Docker Desktop |
| Registry manager | Sonatype Nexus Repository Manager Community Edition |
| Version observed | Nexus 3.99.1-01 |
| Image tested | `redis:latest` |
| Nexus dashboard | `http://localhost:8083` |
| Docker registry connector | `http://localhost:8084` |
| Hosted repository | `docker-hosted` |
| Persistent storage | Docker named volume `nexus-data` |

## Architecture

```text
Ubuntu on WSL (Docker CLI)
        |
        v
Docker Desktop Engine
        |
        | HTTP localhost:8084
        v
Nexus Docker Hosted Repository
        |
        +--- redis:latest

Nexus Web UI: http://localhost:8083
Persistent data: nexus-data volume
```

## Docker Compose

The local `docker-compose.yml` used:

```yaml
services:
  nexus:
    image: sonatype/nexus3:latest
    container_name: nexus
    restart: unless-stopped
    ports:
      - "8083:8081"
      - "8084:8084"
    volumes:
      - nexus-data:/nexus-data

volumes:
  nexus-data:
```

Start Nexus and check the container:

```bash
docker compose up -d
docker ps
```

Open the dashboard at [http://localhost:8083](http://localhost:8083).

**Port note:** Host port 8081 was already occupied by another local container, so the Nexus dashboard was mapped to host port 8083. The Docker hosted repository's HTTP connector was configured to use 8084. The Nexus connector setting and Compose port mapping must match.

## Nexus configuration

In the Nexus UI:

1. Create or select a Docker (hosted) repository named `docker-hosted`.
2. Configure its HTTP connector to use port `8084`.
3. Use connector-based access for this dedicated registry port.
4. Under **Security → Realms**, move **Docker Bearer Token Realm** into the Active list and save.
5. Confirm the repository is online.

The lab used the local Nexus administrator account for authentication. Never commit passwords, tokens, or private keys.

## Authenticate, tag, and push

Log in; Docker prompts for the password:

```bash
docker login localhost:8084 -u admin
```

Tag the local Redis image:

```bash
docker tag redis:latest localhost:8084/redis:latest
```

Push it to Nexus:

```bash
docker push localhost:8084/redis:latest
```

The push succeeded. Nexus returned this manifest digest:

```text
sha256:e2728231060693472a8efb488dd139a8142a01bd0612ae70429bf5b5be924be1
```

Docker displayed an informational notice that only the available single-platform image content was pushed.

## Verify the image in Nexus

In the Nexus dashboard:

1. Select **Browse**.
2. Open **docker-hosted**.
3. Confirm the `redis` component and `latest` tag.

The repository browser showed the `redis:latest` Docker component in `docker-hosted`.

## Pull the image back from Nexus

Remove only the registry-specific tag; the original `redis:latest` tag remains:

```bash
docker rmi localhost:8084/redis:latest
```

Pull the image from Nexus:

```bash
docker pull localhost:8084/redis:latest
```

The pull succeeded and returned the same manifest digest as the push:

```text
sha256:e2728231060693472a8efb488dd139a8142a01bd0612ae70429bf5b5be924be1
```

Verify the pulled image:

```bash
docker images localhost:8084/redis
```

The final listing showed `localhost:8084/redis:latest`.

## Results

| Validation | Result |
|---|---|
| Nexus container running | Passed |
| Nexus dashboard reachable | Passed |
| Registry API responding on port 8084 | Passed |
| Docker Bearer Token Realm activated | Passed |
| Docker login | Passed |
| Image tagged for Nexus | Passed |
| Image pushed to Nexus | Passed |
| Component visible in Nexus Browse | Passed |
| Image pulled back from Nexus | Passed |
| Push and pull manifest digests match | Passed |

## What I learned

- The Nexus web dashboard and Docker registry connector use separate ports.
- Docker Bearer Token Realm is needed for the registry authentication flow.
- An image tag containing the registry host and port targets that registry.
- A successful push should also be verified in the Nexus repository browser.
- Pulling the image back and comparing the manifest digest validates the end-to-end workflow.

## Security considerations

This was a local learning setup using an HTTP registry endpoint on loopback, not a production deployment. For a remotely accessible or production registry, configure TLS, use appropriately scoped credentials, and follow suitable security controls. Do not publish real credentials or private keys.

## Screenshots

The following screenshots provide visual evidence of the repository setup and the end-to-end Docker image workflow.

### Repository and Nexus setup

![GitHub repository](new%20repository.png)

![Nexus user created](nexus%20user%20created.png)

### Registry connectivity and image publishing

![Docker registry API verification](nexus-docker-registry-api-verified.png)

![Redis image visible in the Nexus hosted repository](docker-hosted%20redis%20image.png)

![Redis image push succeeded](nexus-redis-image-push-success.png)

### Image retrieval

![Redis image pull succeeded](nexus-redis-image-pull-success.png)

## Cleanup

Stop Nexus while preserving its named volume:

```bash
docker compose down
```

To also delete the persistent repository data:

```bash
docker compose down -v
```

**Warning:** The `-v` option deletes the Nexus data volume, including repository data and configuration.
