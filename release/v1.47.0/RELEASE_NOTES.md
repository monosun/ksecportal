# KSecPortal v1.47.0

**릴리즈 일자**: 2026-12-07

**[플랫폼 업그레이드]** 백엔드 프레임워크를 **Spring Boot 3.5.16 → 4.2.0** 으로 올립니다. 화면·기능·DB 스키마 변경은 없습니다.

---

## 1. 주요 구성요소 버전

| 구성요소 | 이전 | 이후 |
|----------|------|------|
| Spring Boot | 3.5.16 | **4.2.0** |
| Spring Framework | 6.2 | 7.1.0 |
| Spring Security | 6.5 | 7.2.0 |
| Hibernate ORM | 6.6 | 7.4.15 |
| Jackson | 2.x | 3.1.8 |
| Tomcat | 10.1 | 11.0.27 |
| jasypt-spring-boot | 4.0.4 | 5.0.0 (Boot 4 대응) |
| 빌드 Gradle | 8.10 | 8.14 (Boot 4 는 8.14 이상 필요) |

Java 기준은 그대로입니다(소스 17, 실행 JRE 21).

## 2. 코드 변경

- **Jackson 3 전환**: `com.fasterxml.jackson.databind`·`core` → `tools.jackson.*`. 어노테이션(`com.fasterxml.jackson.annotation`)은 그대로입니다.
- **백업 파일 호환**: Jackson 3 는 날짜를 기본으로 ISO 문자열로 기록하므로, 백업 파일 형식은 이전과 같습니다. 이전 버전에서 만든 백업도 그대로 복원할 수 있습니다.
- **제거된 API 교체**: `RestTemplateBuilder` 패키지 이동(`org.springframework.boot.restclient`), `setConnectTimeout/setReadTimeout` → `connectTimeout/readTimeout`, `UriComponentsBuilder.fromHttpUrl` → `fromUriString`.
- **설정 정리**: Hibernate 7 에서 제거된 `MySQL8Dialect` 지정 삭제(자동 감지), Jackson 3 기본값과 같은 `write-dates-as-timestamps` 설정 삭제.
- API 응답 JSON 의 키 순서가 알파벳순으로 바뀝니다(Jackson 3 기본값). 화면 동작에는 영향이 없습니다.

## 3. 보안 참고

- **Spring4Shell (CVE-2022-22965)**: Spring Framework 5.3.18 에서 조치된 취약점으로, 이번 버전(7.1.0)과 이전 버전(6.2) 모두 해당하지 않습니다.
- **Log4Shell (CVE-2021-44228)**: 취약 구성요소인 `log4j-core` 가 포함돼 있지 않습니다. 로깅은 logback 을 사용합니다.

## 4. 업그레이드

```bash
docker compose build backend frontend
docker compose up -d backend frontend
```

DB 마이그레이션은 필요 없습니다. 기존 `.env`·암호화 키(`JASYPT_ENCRYPTOR_PASSWORD`·`PI_ENCRYPTION_KEY`)를 그대로 사용합니다.
