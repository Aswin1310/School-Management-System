# Stage 1: Build the React application
FROM node:20-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

# Default to empty string so client requests go to relative /api/... via Nginx proxy
ARG REACT_APP_API_URL=""
ARG REACT_APP_SHOW_API="false"
ARG CI=false

ENV REACT_APP_API_URL=$REACT_APP_API_URL
ENV REACT_APP_SHOW_API=$REACT_APP_SHOW_API
ENV CI=$CI

RUN npm run build

# Stage 2: Serve static build with Nginx and proxy /api to the backend service
FROM nginx:1.27-alpine

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/build /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
