# Docker interview prep — full-time conversion

---

## Tier 1 — Fundamentals

### Containers vs VMs

||VM|Container|
|---|---|---|
|OS|Full kernel + libs + bins per instance|Shares host kernel|
|Size|GBs|MBs|
|Boot time|Minutes|Milliseconds|
|Isolation|Hardware-level via hypervisor|Process-level via namespaces + cgroups|

**Two Linux primitives that make containers work:**

- **Namespaces** — control what a process can _see_: its own PID tree, network stack, filesystem, users. Each container gets its own isolated view.
- **cgroups** — control what a process can _use_: CPU, memory, I/O limits. Prevents one container from starving others.

**Why containers for microservices:** Running a full VM per service is overkill — GBs of overhead per service, minutes to reboot. Containers give you the same isolation at millisecond startup and MB-level footprint. In a 6-service setup like the Reddit clone, containers can spin up and down independently without booting a full OS every time.

---

### Docker architecture

```
Docker CLI  →  REST API  →  Docker daemon (dockerd)
                                    |
                          ┌─────────┴─────────┐
                       Images            Containers
                          |                   |
                     (read-only)       (image + writable layer)
                          |
                    Docker Registry (Docker Hub / ECR)
```

- **CLI** — sends commands via REST API to the daemon
- **Daemon (dockerd)** — long-running background process that manages everything: images, containers, networking, volumes
- **Registry** — stores images. Daemon pulls from here if image not in local cache
- **Image** — read-only layer stack
- **Container** — image + thin writable layer on top

---

### Container lifecycle

```
Created → Running → Paused (cgroup freezer)
                ↓
            Stopped  →  Removed (rm)
                ↑
            (restart)
```

**Key commands:**

- `docker create` — creates container, doesn't start it
- `docker start` — starts a created/stopped container
- `docker run` — create + start in one command
- `docker stop` — sends SIGTERM → waits 10s → sends SIGKILL (graceful)
- `docker kill` — sends SIGKILL immediately (brutal)
- `docker rm` — deletes container from disk entirely

> `docker stop` vs `docker kill` — both land the container in Stopped state. The difference is _how_: stop is graceful, kill is immediate. Only `docker rm` deletes the container.

**`docker run nginx` — full walkthrough:**

1. CLI sends REST API call to daemon
2. Daemon checks local image cache — pulls from registry if missing (layer by layer)
3. Creates a thin writable layer on top of image layers
4. Sets up namespaces (PID, network, filesystem) and cgroup limits
5. Attaches container to default bridge network, assigns private IP
6. Reads `CMD`/`ENTRYPOINT` from image, starts it as PID 1
7. Container is live — port binding (`-p 8080:80`) maps host → container

---

## Tier 2 — Images & Dockerfile

### Image layers and union filesystem

Every `FROM`, `RUN`, `COPY` instruction creates a new **read-only layer**. The **union filesystem (OverlayFS)** stacks them and presents one merged view to the process.

```
┌─────────────────────────────┐  ← container layer (writable, lost on docker rm)
├─────────────────────────────┤
│  Layer 4 — COPY . /app      │  ← changes often
├─────────────────────────────┤
│  Layer 3 — pip install      │  ← changes rarely
├─────────────────────────────┤
│  Layer 2 — python:3.11-slim │  ← almost never changes
├─────────────────────────────┤
│  Layer 1 — Base OS          │  ← never changes
└─────────────────────────────┘
```

**Cache rule:** Unchanged layers = cache hit. First changed layer = **cache bust** — all layers above must rebuild.

This is why layer ordering matters — put stable things at the bottom, changing things at the top.

---

### Dockerfile best practices

**Wrong order — cache busts on every code change:**

```dockerfile
FROM python:3.11
COPY . /app          # copies everything first
RUN pip install -r requirements.txt  # cache busts whenever any file changes
```

**Correct order:**

```dockerfile
FROM python:3.11-slim          # slim = ~50MB vs ~900MB

WORKDIR /app

COPY requirements.txt .        # copy only requirements first
RUN pip install --no-cache-dir -r requirements.txt  # cached until req.txt changes

COPY . /app                    # code copied last — only busts code layer

RUN adduser --disabled-password appuser
USER appuser                   # non-root

CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8001"]  # exec form!
```

**Three optimization wins:**

1. **Layer ordering** — `COPY requirements.txt` → `pip install` → `COPY . /app`
2. **Slim base images** — `python:3.11-slim` not `python:3.11`
3. **Multi-stage builds** — build stage installs compilers, final stage copies only the artifact

**Multi-stage example:**

```dockerfile
FROM python:3.11-slim AS builder
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

FROM python:3.11-slim
COPY --from=builder /usr/local/lib/python3.11 /usr/local/lib/python3.11
COPY . /app
USER appuser
CMD ["uvicorn", "main:app"]
```

**`.dockerignore`** — always add this, prevents junk being sent to daemon:

```
.git
__pycache__
*.pyc
.env
node_modules
```

---

### ARG vs ENV

||ARG|ENV|
|---|---|---|
|Available at|Build time only|Build time + runtime|
|Visible in `docker inspect`|No|Yes|
|Use for|Build-time config (versions)|Runtime config (ports, flags)|

> Never put secrets in ENV in Dockerfile — they're visible in `docker inspect` and image history.

---

## Tier 3 — Networking & Storage

### Network drivers

|Driver|When to use|Isolation|
|---|---|---|
|**bridge**|Default for Compose, single host|Isolated from host, services talk by name|
|**host**|Performance-critical, no port mapping needed|None — shares host network stack|
|**overlay**|Multi-host (Docker Swarm)|VXLAN tunneling across nodes|
|**none**|Batch jobs, max security|Complete — no network access|

**Embedded DNS (127.0.0.11):** On a bridge/Compose network, Docker runs a DNS server at `127.0.0.11`. Service names resolve to container IPs automatically.

So in your Reddit clone auth service:

```
postgresql://postgres:password@db:5432/auth_db
```

`db` resolves to whatever IP Postgres currently has — no hardcoding, no `/etc/hosts`.

---

### Volumes vs bind mounts vs tmpfs

||Named volume|Bind mount|tmpfs|
|---|---|---|---|
|Managed by|Docker|You (host path)|Kernel (RAM)|
|Persists after `docker rm`|Yes|Yes (it's on host)|No|
|Use for|Prod DB data|Local dev hot reload|Secrets, temp data|
|Example|`pg_data:/var/lib/postgresql/data`|`./app:/app`|`--tmpfs /run/secrets`|

**Rule of thumb:**

- Prod data → named volumes (Docker manages location, survives container lifecycle)
- Local dev → bind mounts (live code sync for hot reload)
- Sensitive temp data → tmpfs (never touches disk)

---

## Tier 4 — Docker Compose

### depends_on — the most misunderstood feature

`depends_on` alone only waits for the **container to start**, not for the **service inside to be ready**.

```yaml
# Wrong — auth starts before Postgres accepts connections
services:
  auth-service:
    depends_on:
      - db

# Correct — waits for healthcheck to pass
services:
  auth-service:
    depends_on:
      db:
        condition: service_healthy

  db:
    image: postgres:15
    healthcheck:
      test: ["CMD", "pg_isready", "-U", "postgres"]
      interval: 5s
      timeout: 3s
      retries: 5
```

> Container started ≠ service ready. Postgres takes a few seconds after container start before it accepts connections. Without `condition: service_healthy`, your app crashes on boot.

---

### Compose override files

**Base file** (`docker-compose.yml`) — shared across all environments:

```yaml
services:
  auth-service:
    image: reddit-clone/auth:latest
    ports:
      - "8001:8001"
    networks:
      - app_network
```

**Dev override** (`docker-compose.override.yml`) — **auto-merged** when you run `docker compose up`:

```yaml
services:
  auth-service:
    build: ./auth-service       # build locally instead of pulling image
    volumes:
      - ./auth-service:/app     # bind mount for hot reload
    environment:
      - DEBUG=true
```

**Prod override** (`docker-compose.prod.yml`) — explicit `-f` flag required:

```yaml
services:
  auth-service:
    deploy:
      resources:
        limits:
          memory: 512m
          cpus: "0.5"
    restart: unless-stopped
```

```bash
# Dev (auto-merges override.yml)
docker compose up

# Prod (explicit files)
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d
```

> Dev configs never accidentally leak into prod because you must explicitly pass prod files.

---

### Compose networking — shared-host isolated-databases pattern

```yaml
networks:
  app_network:      # shared — all services communicate here
  auth_net:         # isolated — only auth-service + auth_db
  content_net:      # isolated — only content-service + content_db

services:
  gateway:
    networks: [app_network]

  auth-service:
    networks:
      - app_network   # talks to other services
      - auth_net      # talks to its own DB

  auth_db:
    networks:
      - auth_net      # invisible to content-service by design

  content-service:
    networks:
      - app_network
      - content_net

  content_db:
    networks:
      - content_net   # invisible to auth-service by design
```

**Why this pattern:**

- Services communicate over `app_network` by service name via DNS
- Each DB is on an isolated network — `auth-service` physically cannot reach `content_db`
- Enforces microservices contract at the infrastructure level, not just by convention
- A service can be on multiple networks simultaneously

**Top-level vs service-level networks:**

- Top-level `networks:` → declares and creates the network
- Service-level `networks:` → attaches the service to an already-declared network
- You need both — declaring without attaching does nothing

---

## Tier 5 — Production & Security

### Container security — four hardening layers

**1. Run as non-root user**

```dockerfile
RUN addgroup --system appgroup && adduser --system --ingroup appgroup appuser
USER appuser
```

Default containers run as root. If an attacker escapes, they land on the host as root. `USER appuser` limits the blast radius.

**2. Never bake secrets into images**

```dockerfile
# Wrong — secret baked into every layer, visible in docker history
ENV DB_PASSWORD=supersecret

# Correct — pass at runtime
# docker run -e DB_PASSWORD=$DB_PASSWORD ...
# or via Docker secrets / AWS Secrets Manager
```

**3. Read-only root filesystem**

```yaml
# docker-compose.yml
services:
  auth-service:
    read_only: true
    tmpfs:
      - /tmp        # allow writes only to /tmp if needed
```

Attacker can't write a persistent backdoor to disk.

**4. Drop Linux capabilities**

```yaml
services:
  auth-service:
    cap_drop:
      - ALL
    cap_add:
      - NET_BIND_SERVICE   # only add back what's actually needed
    security_opt:
      - no-new-privileges:true
```

---

### Resource limits

**Why they matter — blast radius containment:** Without limits, one leaky service can OOM-kill every container on the host. With limits, only the offending container is killed.

```yaml
services:
  auth-service:
    mem_limit: 512m
    memswap_limit: 512m    # = mem_limit disables swap (swap hides OOM, hard to debug)
    cpus: "0.5"            # max half a core — prevents noisy neighbor
    restart: unless-stopped
```

**Restart policies:**

|Policy|Behaviour|
|---|---|
|`no`|Never restarts (default)|
|`always`|Always restarts, even after manual stop|
|`unless-stopped`|Restarts on crash, not after manual `docker stop`|
|`on-failure`|Only restarts on non-zero exit code|

> Use `unless-stopped` for production services — survives host reboots, respects manual stops.

---

### Logging & signal handling

**Logging drivers:**

```yaml
services:
  auth-service:
    logging:
      driver: "json-file"       # default — logs on disk
      options:
        max-size: "10m"         # always set this or disk fills up
        max-file: "3"

    # OR for CloudWatch (production on AWS):
    logging:
      driver: "awslogs"
      options:
        awslogs-group: "/reddit-clone/auth-service"
        awslogs-region: "ap-south-1"
```

**SIGTERM and PID 1 — the sleeper concept:**

When `docker stop` runs, it sends SIGTERM to **PID 1**. If `/bin/sh` is PID 1 (shell form CMD), it doesn't forward signals to children — your app gets SIGKILL after 10 seconds, connections are severed.

```dockerfile
# Wrong — shell form, sh becomes PID 1, swallows SIGTERM
CMD uvicorn main:app --host 0.0.0.0 --port 8001

# Correct — exec form, uvicorn IS PID 1, receives SIGTERM directly
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "8001"]
```

With exec form: SIGTERM → uvicorn → finishes in-flight requests → closes DB connections → clean shutdown.

---

## Quick-reference cheat sheet

### One-liners to remember

|Topic|One-liner|
|---|---|
|Container vs VM|Containers share host kernel, isolated via namespaces (see) + cgroups (use)|
|`docker run`|cache check → pull → writable layer → namespaces/cgroups → network → PID 1|
|`docker stop` vs `kill`|stop = SIGTERM→wait→SIGKILL (graceful). kill = SIGKILL now (brutal). Both leave container on disk|
|Image layers|stable layers bottom, changing layers top — first change busts all above|
|Multi-stage builds|build stage compiles, final stage copies artifact — build tools never ship|
|Bridge DNS|Docker DNS at 127.0.0.11 — service names resolve to IPs automatically|
|depends_on|container started ≠ service ready — use `condition: service_healthy`|
|Override files|`.override.yml` auto-merges in dev, prod needs explicit `-f` flags|
|Network isolation|service on multiple networks — app_network for peers, isolated net for its own DB|
|Non-root|`USER appuser` — container escape doesn't get host root|
|Secrets|never `ENV SECRET=...` in Dockerfile — pass at runtime|
|Resource limits|`mem_limit` contains OOM blast, `cpus` prevents noisy neighbor|
|PID 1 / SIGTERM|always use exec form `CMD ["uvicorn", ...]` — shell form swallows SIGTERM|

### Interview answer framework

For any Docker question, anchor to your Reddit clone:

- **Tier 1** → "In our 6-service microservices setup at EPAM..."
- **Tier 2** → "For our FastAPI services, we use python:3.11-slim with layer ordering..."
- **Tier 3** → "Each service has its own isolated DB network, they communicate via app_network..."
- **Tier 4** → "We use depends_on with healthchecks so auth doesn't start before Postgres is ready..."
- **Tier 5** → "In prod we'd run non-root with mem_limit and exec form CMD for clean SIGTERM handling..."