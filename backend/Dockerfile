# Bouwcontext is de repo-root (zie render.yaml `dockerContext: .`), niet backend/ zelf: de
# server serveert ook ../frontend, dus die map moet op dezelfde relatieve plek in de image staan.
# Debian-slim en geen Alpine: argon2 heeft prebuilds voor glibc (zelfde keuze als ACCRD).
FROM node:22-bookworm-slim AS builder
RUN apt-get update && apt-get install -y --no-install-recommends python3 make g++ openssl \
    && rm -rf /var/lib/apt/lists/*
WORKDIR /app/backend
COPY backend/package.json backend/package-lock.json ./
RUN npm ci
COPY backend/prisma ./prisma
RUN npx prisma generate
COPY backend/tsconfig.json ./
COPY backend/src ./src
RUN npm run build

FROM node:22-bookworm-slim AS runtime
RUN apt-get update && apt-get install -y --no-install-recommends openssl ca-certificates \
    && rm -rf /var/lib/apt/lists/*
ENV NODE_ENV=production
WORKDIR /app/backend
COPY --from=builder /app/backend/node_modules ./node_modules
COPY --from=builder /app/backend/dist ./dist
COPY --from=builder /app/backend/prisma ./prisma
COPY backend/package.json ./
COPY frontend /app/frontend
# De artikelbestanden, zodat het importscript ook op Render draait: node dist/importeerArtikelen.js
COPY content /app/content
EXPOSE 4100
# Migraties + seed (admin-account) zijn idempotent en draaien bij elke start — zelfde patroon als ACCRD.
# Daarna de artikelimport (keuze van Job, december 2026): nieuwe artikelen uit content/artikelen/
# komen zo na elke uitrol vanzelf als CONCEPT klaar. Hij publiceert nooit, verstuurt geen
# nieuwsbrief en slaat bestaande artikelen over. Mislukt de import, dan start de site gewoon.
CMD ["sh", "-c", "npx prisma migrate deploy && node dist/seed.js && (node dist/importeerArtikelen.js || echo 'Artikelimport mislukt; de site start toch.') && node dist/index.js"]
