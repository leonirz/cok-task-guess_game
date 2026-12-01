ARG NODE_VERSION=18.17.0-alpine
ARG NGINX_VERSION=1.27-alpine

# Stage 1: Compile React application with Node 18
FROM node:${NODE_VERSION} AS builder

WORKDIR /app

COPY package.json package-lock.json* yarn.lock* ./
RUN npm ci

COPY . .

# Inject relative proxy path at build time (avoids modifying Maker.tsx / Breaker.tsx)
ARG REACT_APP_BACKEND_URL=/api
ENV REACT_APP_BACKEND_URL=${REACT_APP_BACKEND_URL}

RUN npm run build

# Stage 2: Serve static build and act as reverse proxy via NGINX
FROM nginx:${NGINX_VERSION}

# Copy custom reverse proxy & load balancer configuration
COPY default.conf /etc/nginx/conf.d/default.conf

# Copy Create React App production build
COPY --from=builder /app/build /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]