# syntax=docker/dockerfile:1

# The dependency stage is separate so the npm cache/install layer can be
# reused when application source files change without changing the lockfiles.
FROM node:24-bookworm-slim AS deps
WORKDIR /app

# Copy manifests before source code to maximize Docker layer reuse. npm ci
# installs exactly the committed package-lock.json dependency graph.
COPY package.json package-lock.json ./
RUN npm ci

# Next.js evaluates next.config.ts while building. Public configuration used
# by the browser or the rewrite must therefore be supplied at build time.
FROM node:24-bookworm-slim AS builder
WORKDIR /app
ENV NEXT_TELEMETRY_DISABLED=1

ARG NEXT_PUBLIC_API_URL=http://localhost:5000
ARG NEXT_PUBLIC_SUPABASE_URL
ARG NEXT_PUBLIC_SUPABASE_ANON_KEY
ENV NEXT_PUBLIC_API_URL=${NEXT_PUBLIC_API_URL} \
    NEXT_PUBLIC_SUPABASE_URL=${NEXT_PUBLIC_SUPABASE_URL} \
    NEXT_PUBLIC_SUPABASE_ANON_KEY=${NEXT_PUBLIC_SUPABASE_ANON_KEY}

COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

# The runtime stage excludes the build toolchain and development packages.
# This repository does not enable Next.js standalone output, so next start
# runs with the production .next tree and pruned runtime dependencies.
FROM node:24-bookworm-slim AS runner
WORKDIR /app
ARG NEXT_PUBLIC_API_URL=http://localhost:5000
ENV NODE_ENV=production \
    NEXT_TELEMETRY_DISABLED=1 \
    PORT=3000 \
    NEXT_PUBLIC_API_URL=${NEXT_PUBLIC_API_URL}

# The official Node image provides the non-root node user. Pruning is done
# before switching users because npm must update node_modules during pruning.
COPY package.json package-lock.json ./
COPY --from=deps /app/node_modules ./node_modules
RUN npm prune --omit=dev

COPY --from=builder --chown=node:node /app/public ./public
COPY --from=builder --chown=node:node /app/.next ./.next
COPY --from=builder --chown=node:node /app/next.config.ts ./next.config.ts

USER node
EXPOSE 3000

# There is no dedicated frontend health endpoint. The root page is used only
# as a liveness signal; it is not a database-readiness check.
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
  CMD-SHELL node -e "fetch('http://127.0.0.1:3000/').then((r) => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"

# --hostname makes the server reachable through the container network rather
# than only through a loopback interface.
CMD ["npm", "start", "--", "--hostname", "0.0.0.0"]
