---
alwaysApply: false
applyTo: "**/docker-compose.yml,**/docker-compose.yml.*,**/docker-compose.yaml,**/docker-compose.yaml.*,**/compose.yml,**/compose.yml.*,**/compose.yaml,**/compose.yaml.*,**/docker-compose.*.yml,**/docker-compose.*.yml.*,**/docker-compose.*.yaml,**/docker-compose.*.yaml.*,**/compose.*.yml,**/compose.*.yml.*,**/compose.*.yaml,**/compose.*.yaml.*"
description: Docker Compose conventions
globs: ["**/docker-compose.yml", "**/docker-compose.yml.*", "**/docker-compose.yaml", "**/docker-compose.yaml.*", "**/compose.yml", "**/compose.yml.*", "**/compose.yaml", "**/compose.yaml.*", "**/docker-compose.*.yml", "**/docker-compose.*.yml.*", "**/docker-compose.*.yaml", "**/docker-compose.*.yaml.*", "**/compose.*.yml", "**/compose.*.yml.*", "**/compose.*.yaml", "**/compose.*.yaml.*"]
paths: ["**/docker-compose.yml", "**/docker-compose.yml.*", "**/docker-compose.yaml", "**/docker-compose.yaml.*", "**/compose.yml", "**/compose.yml.*", "**/compose.yaml", "**/compose.yaml.*", "**/docker-compose.*.yml", "**/docker-compose.*.yml.*", "**/docker-compose.*.yaml", "**/docker-compose.*.yaml.*", "**/compose.*.yml", "**/compose.*.yml.*", "**/compose.*.yaml", "**/compose.*.yaml.*"]
trigger: glob
---

# Docker Compose

Follow these sources in order. A source that is missing, or too vague to settle the case, is completed by the next one for that point only:

1. The `docker-skills:docker-compose-patterns` skill, invoked, never consulted online
2. [**Compose** specification](https://github.com/compose-spec/compose-spec/blob/main/spec.md)

The rules in this file override all of them on any conflict.

## File

- Name the file `docker-compose.yml` (`compose.yml` is fine too), with no `version:` field, removed in [**Compose**](https://docs.docker.com/compose/) v2.

## Services

Order the keys like this, omitting the ones you don't need, then any other key alphabetically:

1. `build` / `image`
2. `container_name`
3. `restart`
4. `environment`
5. `volumes`
6. `ports`
7. `depends_on`
8. `healthcheck`

- Set `restart: unless-stopped` on long-running services, and `restart: on-failure` on one-shot and migration containers.
- Write `environment:` in map syntax:

```yaml
environment:
  POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
  POSTGRES_USER: app
```

## depends_on

- For a long-running service, use `condition: service_healthy` when the dependent needs it ready for connections (database, broker), and `condition: service_started` otherwise.
- Give that service a `healthcheck:` block when its image has no native `HEALTHCHECK`.
- Use `condition: service_completed_successfully` for a one-shot container (migration, seed, init) that must exit successfully before its dependent starts:

```yaml
depends_on:
  db:
    condition: service_healthy
  migrate:
    condition: service_completed_successfully
```
