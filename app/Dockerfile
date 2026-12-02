# Giai doan build: dung image co san Gradle va JDK 17
FROM gradle:8.10.2-jdk17 AS build
WORKDIR /src
COPY build.gradle settings.gradle ./
COPY src ./src
RUN gradle --no-daemon bootJar

# Giai doan chay: chi dung JRE 17 va tep jar
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

# Tao va su dung user thuong (khong phai root)
RUN addgroup -S app && adduser -S app -G app

COPY --from=build --chown=app:app /src/build/libs/shoplite.jar /app/shoplite.jar

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

USER app

EXPOSE 8080

HEALTHCHECK --interval=10s --timeout=3s --start-period=20s --retries=3 \
  CMD wget -qO- http://localhost:${SERVER_PORT:-8080}/actuator/health | grep -q '"status":"UP"' || exit 1

ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]
