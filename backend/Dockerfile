# Build context is the repository root: docker build -f backend/Dockerfile .
FROM eclipse-temurin:21-jdk@sha256:a23dfdaf46f0fed2a5332565fe504fc02cfe0149ca68f6a58722ab96020cf68d AS build
WORKDIR /workspace
COPY . .
RUN ./gradlew :backend:bootJar --no-daemon

FROM eclipse-temurin:21-jre@sha256:29a28010cbba870b62ada5c495c258393aef8476c9ba886059de4901024bbd6b
WORKDIR /app
COPY --from=build /workspace/backend/build/libs/*.jar app.jar
# The commit it was built from, shown on the page "System-Status"; the CD passes it.
ARG BITS_VERSION=dev
ENV BITS_VERSION=$BITS_VERSION
EXPOSE 8080
# nobody: the app writes nowhere but /tmp, so it needs no user of its own, and never runs as root, also locally.
USER 65534:65534
ENTRYPOINT ["java", "-jar", "app.jar"]
