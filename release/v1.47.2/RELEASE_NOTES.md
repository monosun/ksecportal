# KSecPortal v1.47.2

**릴리즈 일자**: 2026-12-07

**[보안 수정]** 문서 변환 서버(gotenberg)에 들어 있던 Java4Shell(CVE-2026-114938) 취약 JRE 를 수정 버전으로 교체합니다. 백엔드·화면·DB 변경은 없습니다.

---

## 1. gotenberg 의 Java4Shell 대응

- **원인**: v1.47.1 에서 백엔드 JDK 는 수정 버전으로 고정했지만, 오피스 문서 미리보기에 쓰는 gotenberg 이미지에도 별도의 Java 가 들어 있습니다. 공식 이미지 8.40.0 의 Java 는 취약한 21.0.13+9 라서, 이미지를 새로 받는 것만으로는 해결되지 않습니다.
- **위험도**: 낮음. 이 Java 는 PDF 병합 도구(pdftk)만 사용하고, 포털은 gotenberg 의 LibreOffice 변환 기능만 호출합니다. gotenberg 포트도 외부에 노출하지 않습니다.
- **조치**: `gotenberg/Dockerfile` 에서 기존 JRE 를 제거하고 Temurin 21.0.13.1+2 로 교체했습니다.

## 2. 업그레이드

**gotenberg 이미지를 반드시 다시 빌드해야 적용됩니다.** 백엔드와 프론트엔드만 다시 빌드하면 gotenberg 는 바뀌지 않을 수 있습니다.

```bash
docker compose build --pull gotenberg backend frontend
docker compose up -d
```

배포 후 아래 두 명령의 결과가 모두 `21.0.13.1+2` 이상인지 확인합니다.

```bash
docker compose exec backend java -version
docker compose exec gotenberg java -version
```

DB 마이그레이션은 필요 없습니다.
