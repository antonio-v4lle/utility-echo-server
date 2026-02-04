##############
# Create a Nginx layer to process serve static content, and proxy PHP requests
##############
FROM node:16.12.0 as websocket

RUN mkdir -p /opt/apps/default
WORKDIR /opt/apps/default

COPY laravel-echo-server.json laravel-echo-server.json

RUN npm install -g laravel-echo-server

EXPOSE 6001

CMD [ "laravel-echo-server", "start"]