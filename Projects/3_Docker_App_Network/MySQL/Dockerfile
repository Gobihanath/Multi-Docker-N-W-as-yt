FROM mysql:8.0

WORKDIR /app

## set environment variables
ENV MYSQL_ROOT_PASSWORD=root

ENV MYSQL_DATABASE=demodb

## Copy the initialization script
COPY init.sql /docker-entrypoint-initdb.d/

## Expose the MySQL port
EXPOSE 3307




# docker run -dp  3307:3306 mysql_container mysql_image