
FROM node:22-alpine AS builder

WORKDIR /app

COPY package.json package-lock.json ./
COPY backend/package.json ./backend/package.json
COPY frontend/package.json ./frontend/package.json

RUN npm ci

COPY backend ./backend

RUN npm run build --workspace backend


FROM node:22-alpine AS production

WORKDIR /app

COPY package.json package-lock.json ./
COPY backend/package.json ./backend/package.json
COPY frontend/package.json ./frontend/package.json

RUN npm ci --omit=dev

COPY --from=builder /app/backend/dist ./backend/dist

COPY backend/src/db/schema.sql ./backend/src/db/schema.sql

WORKDIR /app/backend

ENV NODE_ENV=production

EXPOSE 5000

CMD ["node", "dist/server.js"]
