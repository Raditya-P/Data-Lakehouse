FROM eclipse-temurin:21-jre-alpine

RUN addgroup -S trino && adduser -S -G trino trino

WORKDIR /app
COPY --chown=trino:trino trino-cli-458-executable.jar ./trino
RUN chmod 0755 ./trino

USER trino

ENTRYPOINT ["/bin/sh", "-c", "sleep 30 && ./trino --server http://trino_container:8080"]
