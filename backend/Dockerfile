FROM gradle:8.14-jdk17 AS builder
WORKDIR /app
COPY build.gradle settings.gradle ./
COPY src ./src
RUN gradle bootJar --no-daemon -x test

# Java4Shell(CVE-2026-114938) 수정 빌드 이상으로 고정 — 21.0.13+9 이하는 취약(AVX-512 CPU 에서 원격 코드 실행).
# 움직이는 태그(21-jre-alpine)는 캐시된 옛 이미지로 빌드될 수 있어 버전을 명시한다. 올릴 때는 이 버전 이상으로.
FROM eclipse-temurin:21.0.13.1_2-jre-alpine
RUN addgroup -S appgroup && adduser -S appuser -G appgroup && \
    apk add --no-cache su-exec
WORKDIR /app
COPY --from=builder /app/build/libs/*.jar app.jar
COPY docker-entrypoint.sh /docker-entrypoint.sh
RUN chmod +x /docker-entrypoint.sh && \
    chown appuser:appgroup app.jar
EXPOSE 8080
ENTRYPOINT ["/docker-entrypoint.sh"]
