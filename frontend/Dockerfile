# Stage 1 — build the app into static files
FROM node:24-alpine AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2 — small image that only serves the build (no nginx)
FROM node:24-alpine
WORKDIR /app
RUN apk update && apk upgrade && rm -rf /var/cache/apk/*
COPY --from=build /app/node_modules ./node_modules
COPY --from=build /app/dist ./dist
COPY vite.preview.config.js ./vite.config.js
EXPOSE 4173
CMD ["./node_modules/.bin/vite", "preview", "--host", "0.0.0.0", "--port", "4173"]
