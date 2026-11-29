# Phase 2.1 — SmartFlood Docker Implementation

This document explains the Dockerfiles and Docker build contexts added for the
SmartFlood V5 application. It is intentionally tied to the current source
layout and service behavior rather than being a generic Docker tutorial.

## 1. SmartFlood container architecture

SmartFlood is packaged as three independently deployable containers:

| Service | Source directory | Container port | Process |
| --- | --- | ---: | --- |
| Frontend | `Frontend/` | 3000 | Next.js production server |
| API | `Backend/api/` | 5000 | Next.js production server |
| AI | `Backend/ai/` | 8000 by default | Gunicorn with Uvicorn workers |

The intended request path remains:

```text
Browser
  -> Frontend /api/* rewrite
  -> Backend/api
  -> Backend/ai for AI operations
```

The frontend is the public web boundary. The API and AI services can later be
kept on private ECS networking. MongoDB Atlas and Supabase remain external
managed dependencies.

## 2. What Docker solves for this application

Docker gives each service a repeatable filesystem, runtime, dependency
installation process, startup command, exposed port, and health signal. This
reduces differences between local development, CI, and a future ECS/Fargate
task.

Docker does not automatically solve credentials, database access, DNS, TLS,
AWS networking, or application readiness. Those remain deployment concerns.

## 3. Runtime version decisions

The Node services use:

```text
node:24-bookworm-slim
```

Next.js 16 requires Node.js 20.9 or newer. Node 24 is an LTS line and matches
the Node 24 development environment observed during preparation. Node 26 is
also an LTS option, but Node 24 minimizes unverified runtime change for this
application. The image uses an explicit version line rather than `latest`.

The AI service uses:

```text
python:3.12-slim-bookworm
```

Python 3.12 matches the existing local Python environment and remains in
security support. The repository does not declare a Python version, and the
requirements file uses compatible ranges rather than a fully hashed lockfile.
This image choice is therefore conservative; upgrading to Python 3.13 should
be a separate compatibility-tested change.

For higher supply-chain reproducibility, future CI should pin these image tags
to approved digests. That is intentionally not introduced in this phase.

## 4. Frontend Dockerfile

File: `Frontend/Dockerfile`

The frontend uses three stages:

1. `deps` copies `package.json` and `package-lock.json`, then runs `npm ci`.
2. `builder` copies the installed dependencies and source, then runs
   `npm run build`.
3. `runner` copies the production build and prunes development dependencies.

The repository does not enable Next.js standalone output. The runtime therefore
uses the normal `.next` output, the production `node_modules`, the `public`
directory, and `next start`.

### Important frontend instructions

- `WORKDIR /app` gives every stage the same predictable application root.
- `COPY package.json package-lock.json` happens before source copying so the
  dependency layer remains cacheable.
- `npm ci` uses the committed npm lockfile exactly and does not resolve a new
  dependency graph.
- `NEXT_PUBLIC_API_URL`, `NEXT_PUBLIC_SUPABASE_URL`, and
  `NEXT_PUBLIC_SUPABASE_ANON_KEY` are build arguments because Next.js evaluates
  the configuration and public client values during the build.
- Only public configuration may be passed through those build arguments.
  Service-role keys and weather-provider keys must never be build arguments.
- `npm prune --omit=dev` keeps the runtime image smaller after the build.
- The official `node` user runs the final process instead of root.
- `--hostname 0.0.0.0` makes the server reachable through the container
  network.
- The root page is used as a frontend liveness check because no dedicated
  frontend health endpoint exists.

### Frontend API URL behavior

The application code calls relative browser paths such as `/api/auth/login`.
`Frontend/next.config.ts` rewrites those paths to `NEXT_PUBLIC_API_URL`.

In the current architecture, the rewrite is handled by the Next.js frontend
server, so an internal API service name can be used as the build-time rewrite
destination. The browser itself must not be expected to resolve an internal
Docker or ECS DNS name. If the application later makes direct browser-to-API
requests, the URL strategy must be revisited.

Example build-time configuration:

```text
NEXT_PUBLIC_API_URL=http://smartflood-api.internal:5000
NEXT_PUBLIC_SUPABASE_URL=https://example.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=<public-anon-key>
```

The example values are configuration placeholders only. They are not stored in
the Dockerfile.

## 5. API Dockerfile

File: `Backend/api/Dockerfile`

The API follows the same three-stage Node pattern:

1. Install exact npm dependencies with `npm ci`.
2. Build the existing Next.js route-handler application.
3. Run `.next` with production dependencies as the non-root `node` user.

The existing package script already binds the API to port 5000. The Docker
command adds an explicit all-interface hostname without changing the package
script or API behavior.

The API image does not receive `AI_BACKEND_URL`, MongoDB credentials, Supabase
credentials, session secrets, or QR encryption keys at build time. Those values
belong to runtime injection through ECS or another deployment system.

The Docker health check calls the existing `/api/health` endpoint. That route
is currently a static liveness response; it does not prove that MongoDB,
Supabase, or the AI service is reachable.

## 6. AI Dockerfile

File: `Backend/ai/Dockerfile`

The AI service uses one runtime image rather than multiple build stages. The
current `requirements.txt` does not define a separate compiled build artifact,
so a single slim runtime with an isolated virtual environment is sufficient.

Important decisions:

- `python:3.12-slim-bookworm` supplies the interpreter and a small Debian base.
- `python -m venv /opt/venv` isolates application packages from system Python.
- `pip install --no-cache-dir -r requirements.txt` avoids retaining pip cache
  data in the image while preserving the existing dependency ranges.
- The application runs as the dedicated `smartflood` user.
- `PORT` defaults to 8000 but remains overridable by ECS.
- The command preserves the existing Gunicorn/Uvicorn architecture and expands
  `PORT` at runtime.
- `/health` is used as a liveness check only.

The dependency ranges are not fully reproducible across time. A future phase
may introduce a reviewed Python lockfile or hashes, but this phase does not
change `requirements.txt`.

## 7. Dependency installation strategy

The Node services use npm because the repository contains committed,
manifest-matching npm lockfiles and no workspace configuration.

```text
npm ci       build-stage installation
npm run build
npm prune --omit=dev   runtime-stage reduction
```

`npm install` was intentionally not used in the Dockerfiles because it may
resolve newer versions within package ranges and update the dependency graph.

The AI service uses the existing requirements file. No dependency upgrade or
silent version change was introduced.

## 8. Build context and `.dockerignore`

Each service has its own `.dockerignore`:

- `Frontend/.dockerignore`
- `Backend/api/.dockerignore`
- `Backend/ai/.dockerignore`

They exclude local environments, Git metadata, dependency directories, build
output, Python caches, logs, and local Docker artifacts.

The exclusions matter because Docker sends the build context to the daemon or
builder. Without them, local `node_modules`, `.next`, `.venv`, and dotenv files
could increase build size or accidentally enter image layers.

The Dockerfiles still explicitly copy only the artifacts needed by the final
runtime stage. The builder may see source files, but the final image does not
copy tests, documentation, or local development directories.

## 9. Frontend/API/AI separation

Separate images preserve the existing service boundaries:

- Frontend owns the UI, frontend rewrites, public assets, and server-side
  weather routes.
- API owns authentication, sessions, RBAC, business routes, MongoDB/Supabase
  access, and the AI bridge.
- AI owns recommendation calculations and AI persistence operations.

Combining the services into one image would simplify local startup but would
make independent scaling, network isolation, and ECS deployment less clear.

## 10. Container networking fundamentals

Inside a container, `localhost` refers to that same container. It does not
refer to another ECS task.

Therefore, later ECS configuration must use service discovery or an internal
load-balancer address, for example:

```text
Frontend rewrite destination -> http://smartflood-api.internal:5000
API AI_BACKEND_URL          -> http://smartflood-ai.internal:8000
```

These addresses are deployment configuration, not hardcoded application URLs.

The current frontend uses relative `/api/*` browser requests, which preserves
the public browser boundary at the frontend.

## 11. Environment variable management

Build-time public frontend values:

- `NEXT_PUBLIC_API_URL`
- `NEXT_PUBLIC_SUPABASE_URL`
- `NEXT_PUBLIC_SUPABASE_ANON_KEY`

Runtime values:

- Frontend weather provider keys.
- API database, Supabase, session, QR, CORS, and AI URL settings.
- AI database, Supabase, and CORS settings.

The Dockerfiles contain no credentials and no `.env` files. ECS should inject
private values through Secrets Manager or Parameter Store. Public values still
need careful environment separation because they are embedded into the
frontend build output.

## 12. Build-time versus runtime configuration

Build-time values become part of the generated frontend bundle or Next.js
rewrite configuration. Changing them generally requires a new frontend image.

Runtime values are read by the running service and can be supplied by ECS task
definitions without rebuilding the image. `AI_BACKEND_URL` is intentionally a
runtime API setting. Private database and credential values are also runtime
settings.

A future deployment pipeline should build a frontend image per environment or
adopt a reviewed runtime configuration mechanism. It should never put private
secrets into public `NEXT_PUBLIC_*` variables.

## 13. Container security decisions

- Final Node processes run as the image-provided non-root `node` user.
- The AI process runs as the dedicated `smartflood` user.
- Secrets are not copied into build contexts or image layers.
- Development dependencies are pruned from Node runtime images.
- Python pip cache is disabled.
- Slim Debian-based images reduce unnecessary packages compared with full
  images.
- The images expose only their service ports; network exposure is an ECS
  security-group decision.

The current Dockerfiles use version tags rather than immutable digests for
readability. CI should later approve and pin image digests before production.

## 14. Health checks and limitations

| Service | Check | Limitation |
| --- | --- | --- |
| Frontend | `GET /` | No dedicated frontend endpoint exists. |
| API | `GET /api/health` | Static liveness response only. |
| AI | `GET /health` | Static liveness response only. |

These checks answer whether the process can serve an HTTP response. They do
not verify external databases, Supabase, weather providers, or API-to-AI
connectivity. Staging smoke tests must verify those integrations separately.

## 15. Common troubleshooting scenarios

### `npm ci` fails

Check that the Docker build context contains the service-local
`package.json` and `package-lock.json`, that no alternate lockfile is being
used, and that the selected Node image meets Next.js 16's Node requirement.

### The frontend calls `localhost:5000` in deployment

The frontend was built without the intended `NEXT_PUBLIC_API_URL` build
argument. Rebuild with the environment's approved rewrite destination. Do not
make the browser resolve an internal ECS hostname.

### The API cannot reach AI

Check the runtime `AI_BACKEND_URL`, ECS service discovery/DNS, security groups,
port 8000, and whether the AI task is healthy.

### ECS marks a task unhealthy

Check the container port, the health-check path, startup grace period, process
logs, and whether the service binds to `0.0.0.0`.

### The AI container exits immediately

Check `PORT`, the Gunicorn command, import paths, required runtime variables,
and CloudWatch logs. The AI image expects `app.main:app` from `/app`.

### A secret appears missing

Confirm ECS secret injection and task-role permissions. Do not add the secret
to a Dockerfile, build argument, repository file, or image layer.

## 16. Future AWS ECS/Fargate use

The resulting images are intended to map to three ECS task definitions:

```text
smartflood-frontend  -> port 3000 -> public ALB target
smartflood-api       -> port 5000 -> private service networking
smartflood-ai        -> port 8000 -> private service networking
```

ECR will store immutable Git SHA or digest-identified images. ECS will provide
runtime environment variables, secrets, networking, logging, and deployment
health checks. Terraform and CI/CD are intentionally outside this phase.

## Phase 2.1 validation status

Implemented in this phase:

- Three educational, production-oriented Dockerfiles.
- Three service-specific `.dockerignore` files.
- This implementation explanation.

Not performed in this phase:

- Docker image builds.
- Container startup tests.
- Application integration tests.
- ECS deployment.
- AWS access or provisioning.

The distinction is intentional: Dockerfile implementation is complete, but
image and runtime validation remain the next phase's work.
