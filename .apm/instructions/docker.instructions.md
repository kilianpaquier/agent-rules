---
alwaysApply: false
applyTo: "**/Dockerfile,**/Dockerfile.*,**/*.dockerfile,**/*.dockerfile.*"
description: Dockerfile conventions
globs: ["**/Dockerfile", "**/Dockerfile.*", "**/*.dockerfile", "**/*.dockerfile.*"]
paths: ["**/Dockerfile", "**/Dockerfile.*", "**/*.dockerfile", "**/*.dockerfile.*"]
trigger: glob
---

# Dockerfile

Follow these sources in order. A source that is missing, or too vague to settle the case, is completed by the next one for that point only:

1. The `docker-skills:docker-build-strategies` skill, invoked, never consulted online
2. **Docker** [building best practices](https://docs.docker.com/build/building/best-practices/)

The rules in this file override all of them on any conflict.

## Stages

- Write a multi-stage build, each stage under a comment banner with a named `AS <stage>`:

```dockerfile
#############################
#        STAGE BUILD        #
#############################
FROM golang:1.23.4 AS build
```

- Build on a language-specific image.
- Run on the smallest viable image, picked in this order:
  1. `scratch`: static binary needing no shared libs or CA certs.
  2. `gcr.io/distroless/static-debian12:nonroot`: needs CA certs or minimal libc (*e.g.* a static binary making HTTPS calls).
  3. `alpine`: fallback when a runtime environment is needed (*e.g.* a JRE for Java).

## Instructions

- Set `WORKDIR /app` in every stage.
- Declare `ARG` before its first use.
- Write a multi-file `COPY` with one path per line and a `\` continuation.
- Write `ENTRYPOINT` in JSON array syntax (`ENTRYPOINT [ "/app/binary" ]`), preferred over `CMD` for binaries.
- Set a non-root `USER` in the run stage, numeric on `scratch` (`USER 65534`), and skip it on `distroless:nonroot`, already non-root.
- Leave `WORKDIR`, `ENTRYPOINT`, `CMD` and `USER` out of an image meant to be layered onto another (*e.g.* a sandbox kit mixin).

## Labels

Use the [**OCI**](https://opencontainers.org) image spec labels, `authors` and `vendor` first, then the rest alphabetically:

```dockerfile
LABEL org.opencontainers.image.authors="name <email>"
LABEL org.opencontainers.image.vendor="name"

LABEL org.opencontainers.image.description="..."
LABEL org.opencontainers.image.documentation="..."
LABEL org.opencontainers.image.licenses="MIT"
LABEL org.opencontainers.image.source="..."
LABEL org.opencontainers.image.title="..."
LABEL org.opencontainers.image.url="..."
```

## Build args

Declare the standard build args in the build stage, plus `ARG CGO_ENABLED=0` on a Go project:

```dockerfile
ARG GIT_COMMIT
ARG GIT_REF_NAME
ARG VERSION=v0.0.0
```
