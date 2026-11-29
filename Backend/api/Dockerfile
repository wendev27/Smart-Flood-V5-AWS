# syntax=docker/dockerfile:1

# Install from the committed npm lockfile in its own layer. Keeping manifests
# separate from source makes dependency layers reusable across code changes.
FROM node:24-bookworm-slim AS deps
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci

# The API is a Next.js route-handler application, so its production artifact
# is produced by the existing next build script without changing API behavior.
FROM node:24-bookworm-slim AS builder
WORKDIR /app
ENV NEXT_TELEMETRY_DISABLED=1
COPY --from=deps /app/node_modules ./node_modules
COPY . .
RUN npm run build

# Keep only the production Next.js output and production dependencies in the
# final image. AI_BACKEND_URL and database credentials are runtime variables;
# they must not be baked into this image.
FROM node:24-bookworm-slim AS runner
WORKDIR /app
ENV NODE_ENV=production \
    NEXT_TELEMETRY_DISABLED=1 \
    PORT=5000

COPY package.json package-lock.json ./
COPY --from=deps /app/node_modules ./node_modules
RUN npm prune --omit=dev

COPY --from=builder --chown=node:node /app/.next ./.next
COPY --from=builder --chown=node:node /app/next.config.ts ./next.config.ts

USER node
EXPOSE 5000

# The existing endpoint is a liveness check only; it does not test MongoDB,
# Supabase, or the AI service.
HEALTHCHECK --interval=30s --timeout=5s --start-period=20s --retries=3 \
  CMD-SHELL node -e "fetch('http://127.0.0.1:5000/api/health').then((r) => process.exit(r.ok ? 0 : 1)).catch(() => process.exit(1))"

# The package script already selects port 5000. The hostname argument ensures
# the Next.js server listens on the container interface for ECS networking.
CMD ["npm", "start", "--", "--hostname", "0.0.0.0"]
