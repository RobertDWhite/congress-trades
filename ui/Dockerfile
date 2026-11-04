FROM node:24-alpine AS build
WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm install --legacy-peer-deps
COPY . .
RUN npm run build

FROM nginx:1.31-alpine@sha256:785835ea65db4bba6f021acc0f3be91b0fef76a53fe41f8588c6698d2aed0606
# Pull in Alpine security fixes newer than the base image.
RUN apk upgrade --no-cache
COPY --from=build /app/dist /usr/share/nginx/html
COPY nginx.conf.template /etc/nginx/templates/default.conf.template
CMD ["/bin/sh", "-c", ": ${PUBLIC_SITE:=false}; envsubst < /usr/share/nginx/html/app-config.js.template > /usr/share/nginx/html/app-config.js && /docker-entrypoint.sh nginx -g 'daemon off;'"]
EXPOSE 8080
