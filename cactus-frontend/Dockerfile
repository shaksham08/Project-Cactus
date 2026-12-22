# ---------- Stage 1: build ---------- 

FROM node:25-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
ARG VITE_API_URL_ARG
ENV VITE_API_URL=$VITE_API_URL_ARG
COPY . .
RUN npm run build

# ---------- Stage 2: build ---------- 

FROM nginx:alpine
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 80
