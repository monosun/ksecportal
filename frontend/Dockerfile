FROM node:24-alpine AS builder
WORKDIR /app
COPY frontend/package.json frontend/package-lock.json ./
RUN npm ci
COPY frontend/ .
# 도움말 메뉴에서 서빙되는 사용자 매뉴얼 — docs/ 가 단일 원본
COPY docs/user-manual.md ./public/help/user-manual.md
COPY docs/images/ ./public/help/images/
# 알기쉬운 보안사례집 — docs/ 가 단일 원본
COPY docs/security-cases-basic.md ./public/help/security-cases-basic.md
COPY docs/security-cases-executive.md ./public/help/security-cases-executive.md
RUN npm run build

FROM debian:bookworm-slim
RUN apt-get update && apt-get install -y --no-install-recommends \
        nginx \
        libnginx-mod-http-headers-more-filter \
    && rm -rf /var/lib/apt/lists/* \
    && rm -f /etc/nginx/sites-enabled/default
COPY --from=builder /app/dist /usr/share/nginx/html
COPY nginx/error-pages /usr/share/nginx/html/error-pages
COPY nginx/nginx-http.conf /etc/nginx/conf.d/00-security.conf
COPY nginx/nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
