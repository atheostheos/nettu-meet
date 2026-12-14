FROM node:16-bullseye AS server
WORKDIR /app
RUN apt-get update && apt-get install -y --no-install-recommends python3 python3-pip make g++ pkg-config && apt-get clean
COPY server/package*.json ./
RUN npm ci --no-audit --no-fund
COPY server/tsconfig.json .
COPY server/src ./src
CMD ["npm", "run", "start:prod"]

FROM node:16-bullseye AS frontend
WORKDIR /app
COPY frontend/package*.json ./
RUN npm ci --no-audit --no-fund
COPY frontend/public ./public
COPY frontend/src ./src
COPY frontend/tsconfig.json .
ENV REACT_APP_SAME_ORIGIN=true
RUN npm run build

FROM nginx:1.28-alpine AS web
COPY --from=frontend /app/build /usr/share/nginx/html
COPY compose/nginx.conf /etc/nginx/conf.d/default.conf
