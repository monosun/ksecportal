# KSecPortal v1.47.1

**릴리즈 일자**: 2026-12-07

**[보안 수정]** Java4Shell(CVE-2026-114938) 대응으로 백엔드 실행 JDK 를 수정 버전에 고정하고, 백엔드 라이브러리를 최신 버전으로 올립니다. 화면·기능·DB 변경은 없습니다.

---

## 1. Java4Shell (CVE-2026-114938) 대응

- **내용**: OpenJDK 17·21·25·27 의 Base64 디코딩 최적화 경로에서 발생하는 메모리 손상 취약점입니다. 공격자가 보낸 Base64 데이터(인증 헤더·쿠키·업로드 등)를 통해 원격 코드 실행이 가능합니다. 단, AVX-512 명령어(avx512f·avx512bw·avx512vbmi·bmi2)를 지원하는 x86-64 CPU 에서만 해당합니다.
- **영향**: Temurin 21 은 21.0.13+9 까지 취약하고, 21.0.13.1+2 에서 수정됐습니다.
- **조치**: 백엔드 실행 이미지를 버전이 정해지지 않은 태그(`eclipse-temurin:21-jre-alpine`)에서 수정 버전 태그(`eclipse-temurin:21.0.13.1_2-jre-alpine`)로 고정했습니다. 버전 없는 태그는 서버에 캐시된 옛 이미지로 빌드될 수 있어, 그 경우 취약한 JDK 가 들어갈 수 있었습니다.
- **확인 방법**: 배포 후 아래 명령의 결과가 `21.0.13.1+2` 이상이면 됩니다.

```bash
docker compose exec backend java -version
```

- **배포 전 임시 완화**(바로 업그레이드할 수 없는 경우): `docker-compose.yml` 의 backend 서비스에 있는 `JAVA_TOOL_OPTIONS` 값을 아래처럼 직접 고친 뒤 `docker compose up -d backend` 로 컨테이너를 다시 만듭니다. 이 값은 compose 파일에 고정돼 있어 **`.env` 에 넣으면 적용되지 않으며**, `docker compose restart` 로도 반영되지 않습니다. 수정 버전 JDK 로 교체하는 것을 대신하지는 않습니다.

```yaml
      JAVA_TOOL_OPTIONS: "-Duser.timezone=Asia/Seoul -XX:-UseBASE64Intrinsics"
```

## 2. 백엔드 라이브러리 업그레이드

| 라이브러리 | 이전 | 이후 |
|------------|------|------|
| jjwt | 0.12.6 | 0.13.0 |
| Apache POI | 5.2.5 | 6.0.0 |
| PDFBox | 3.0.3 | 3.0.8 |
| commons-compress | 1.26.2 | 1.28.0 |
| jsoup | 1.17.2 | 1.24.1 |
| OpenPDF | 1.3.30 | 1.4.3 |

- OpenPDF 2.x 이상은 Java 21(4.0 은 Java 25) 이상으로 빌드돼 있어, Java 17 기준 빌드를 유지하는 이번 버전에서는 1.x 최신판(1.4.3)을 사용합니다.
- 코드 변경은 없습니다.

## 3. 업그레이드

```bash
docker compose build backend frontend
docker compose up -d backend frontend
```

DB 마이그레이션은 필요 없습니다.
