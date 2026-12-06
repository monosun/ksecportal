# KSecPortal — 오픈소스 정보보호 포탈

스타트업·중소기업을 위한 **올인원 정보보안·개인정보보호 관리 시스템**입니다.  
정보보호 관리체계(자산·위협·위험평가·ISMS-P 증적), 보안 운영(정책·취약점·인시던트·보안점검·SAST·보안성 심의),
개인정보보호 라이프사이클(처리현황·수탁사·제공·파기·DPIA·유출·권리행사), 교육·모의훈련, 거버넌스(위원회·내부감사)를 단일 플랫폼에서 관리합니다.

**최신 버전: v1.48.0**

| 버전 | 주요 변경 |
|------|-----------|
| [v1.48.0](release/v1.48.0/RELEASE_NOTES.md) | **[플랫폼 업그레이드]** 프론트엔드 라이브러리 최신화 — **Vite 8·Tailwind CSS 4·vue-router 5·Pinia 4**·VueUse 15·marked 18, 빌드 Node 24, vue-i18n·DOMPurify 등 **알려진 취약점 6건 해소**, 잠금 파일 기준 빌드(`npm ci`) — **지원 브라우저 상향(Chrome 111·Safari 16.4·Firefox 128 이상)**, 백엔드 기능·DB 변경 없음 |
| [v1.47.2](release/v1.47.2/RELEASE_NOTES.md) | **[보안 수정]** 문서 변환 서버(gotenberg)의 **Java4Shell(CVE-2026-114938)** 대응 — 공식 이미지(8.40.0)에 든 취약 JRE 를 수정 버전 Temurin 21.0.13.1+2 로 교체 — 백엔드·화면·DB 변경 없음, **gotenberg 이미지 재빌드 필요** |
| [v1.47.1](release/v1.47.1/RELEASE_NOTES.md) | **[보안 수정]** **Java4Shell(CVE-2026-114938)** 대응 — 백엔드 실행 JDK 를 수정 버전 `eclipse-temurin:21.0.13.1_2-jre-alpine` 으로 고정(버전 없는 태그로 옛 이미지가 쓰이는 것 방지), 라이브러리 최신화(jjwt 0.13.0·POI 6.0.0·PDFBox 3.0.8·commons-compress 1.28.0·jsoup 1.24.1·OpenPDF 1.4.3) — 코드·화면·DB 변경 없음 |
| [v1.47.0](release/v1.47.0/RELEASE_NOTES.md) | **[플랫폼 업그레이드]** 백엔드 **Spring Boot 3.5.16 → 4.2.0**(Spring Framework 7.1·Security 7.2·Hibernate 7.4·Jackson 3·Tomcat 11), jasypt 5.0.0, 빌드 Gradle 8.14 — Jackson 3 패키지 전환·제거된 API 교체, 백업 파일 형식 호환 유지, Spring4Shell·Log4Shell 해당 없음 확인 — 화면·DB 변경 없음 |
| [v1.46.1](release/v1.46.1/RELEASE_NOTES.md) | **[보안 수정]** 웹 취약점 점검(ZAP) 경고 조치 — 정적 파일 응답에 보안 헤더(CSP·X-Frame-Options·Permissions-Policy) 누락 수정(nginx `add_header` 상속 끊김 → `more_set_headers`), 미사용 Google Fonts 외부 스타일시트(SRI 없음) 제거 — 백엔드·DB 변경 없음 |
| [v1.46.0](release/v1.46.0/RELEASE_NOTES.md) | **[보안 강화]** 공격 탐지 **타르핏**(차단 IP 에 3~15초 지연 + 가짜 목록 응답, 쓰기는 503·로그인은 401, 기본값 — 설정에서 즉시 차단 선택), **미끼 데이터 재사용 탐지**(`HONEY_DATA`, 서명된 가짜 레코드 ID 재조회 시 심각·자동 차단), 화면 파일 **SRI**(sha384 integrity) — DB 변경 없음 |
| [v1.45.3](release/v1.45.3/RELEASE_NOTES.md) | **[보안 강화]** **관리자 MFA 필수 기본 켜짐**(저장값이 없으면 켜짐, MFA 미등록 관리자는 등록 전까지 변경 작업 403), 개발자 도구 단축키(F12·Ctrl+Shift+I/J/C) 차단, 우클릭 메뉴 차단(입력칸 제외) — DB 변경 없음 |
| [v1.45.2](release/v1.45.2/RELEASE_NOTES.md) | **[보안 수정]** 초기 비밀번호 변경을 **서버에서 강제**(변경 전 계정은 업무 API 403, 같은 비밀번호 재사용 거절), 비밀 키 교체 지원 `PI_ENCRYPTION_KEY_PREVIOUS`(이전 키로 복호화 후 기동 시 재암호화, 비상연락망 연락처 대상 추가), CSP `script-src` 인라인 차단·`base-uri`·`form-action`, 로그인 화면 버전 표기 제거, 소스맵 비활성 명시, 소스 보기 단축키 새로고침 — DB 변경 없음 |
| [v1.45.1](release/v1.45.1/RELEASE_NOTES.md) | 소스 취약점 점검 **점검 이력 일괄 삭제** — 목록 앞 체크박스(머리글로 현재 페이지 전체 선택)와 **선택 삭제 (N)** 버튼, `DELETE /api/source-scan/scans?ids=` (MANAGER+, 최대 500건, 건별 감사 로그), 공격 탐지 화면 라벨의 SAST 하드코딩 비밀 오탐 2건 정리 — DB 변경 없음 |
| [v1.45.0](release/v1.45.0/RELEASE_NOTES.md) | **공격 탐지(자동화·AI) 신설**(보안 운영 > 공격 탐지) — 허니팟(공격 도구 경로·robots.txt/숨김 링크 미끼 경로), **LLM 에이전트 미끼 지시문**, 허니토큰·미끼 계정, **행위 점수**(속도·간격 균일성·404/403 열거·오류 후 즉시 재시도·429 초과·도구/AI 크롤러 UA, 1분 주기), 심각 등급 **IP 자동 차단**·허용 목록(CIDR), 메일·Slack·수신함 알림, 침해사고 전환. 보완: **IP 단위 로그인 차단**(크리덴셜 스터핑), **출발지 IP 위조 방지**(X-Real-IP 기준), **관리자 MFA 필수** 옵션, nginx 429 표본 보고. 신규 테이블 `detection_events`·`detection_blocked_ips`(자동 생성), 메뉴 권한 `attack_detection` |
| [v1.44.2](release/v1.44.2/RELEASE_NOTES.md) | **[보안 수정]** CodeQL 재검사 잔여 조치 — 관리자 승인/거부 링크 결과 화면 **저장형 XSS 수정**(사용자 이름·이메일 HTML 이스케이프)·예외 메시지 노출 제거, 법제처 프록시 예외 메시지 노출 제거, 정책 문서 장 제목 분석 **ReDoS 잔여 1건 제거**(정규식 → 대시 위치 탐색), CI 워크플로 기본 `permissions: contents: read`, SSRF 3건·CSRF 오탐 처리 — DB 변경 없음 |
| [v1.44.1](release/v1.44.1/RELEASE_NOTES.md) | **[보안 수정]** CodeQL·Dependabot·시크릿 스캔 심각/높음 조치 — **SSRF 차단**(관련 사이트 수집: 루프백·클라우드 메타데이터·사설망 주소와 그쪽 리다이렉트 차단, 홉마다 재검사, 폐쇄망용 `RELATED_SITE_ALLOW_PRIVATE_NETWORK`; 법제처 프록시 `target`·`mst` 파라미터 주입 차단), **ReDoS 17건 제거**(정책 문서 추출·장/조 분석·SAST 규칙·문자셋 탐지·비밀번호 검사, 비밀번호 최대 128자), **프론트 의존성 업데이트**(axios 1.21·dompurify 3.4.17·vue 3.5.45·vue-i18n 11·SheetJS 0.20.3·vite 6), 도움말 HTML 속성 이스케이프 보강, CSRF·Slack 웹훅 예시값 오탐 처리. 소스코드 점검 **Dependabot 조회 실패(page 파라미터 400) 수정**, CodeQL Java 분석용 **Gradle Wrapper 8.10.2** 추가 — DB 변경 없음 |
| [v1.44.0](release/v1.44.0/RELEASE_NOTES.md) | ISMS-P 증적관리 **항목별 전년도 증적 가져오기**(통제항목 팝업에서 이 항목의 이전 연도 증적을 연도별로 골라 복사 — 첨부파일 실물 복제·현재상태/의견 선택 복사, `📋 N년 증적 가져옴` 표시, 가져오기 초기화 대상 포함), **증적 유효기간**(코드관리 `ISMS-P 101항목` 에서 항목별 설정 1개월~3년, 만료일 = 증적 기준일 + 유효기간 — 새 첨부파일 업로드 시 갱신·전년도 복사 시 원본 기준일 승계, 증적관리 목록 `증적 유효기간` 열·`유효/D-n/만료` 배지·**만료·임박 필터**, 팝업 항목 정보·증적별·수정 화면에 만료일 표시) — DB 자동 반영(마이그레이션 불필요) |
| [v1.43.1](release/v1.43.1/RELEASE_NOTES.md) | 보안정책관리 **문서번호 자동 부여**(비워 두면 분류 키워드 + 일련번호 — 규정 REG·지침 GDL·가이드 GDE·절차서 PRC·매뉴얼 MNL·기타 ETC, 예: `REG-001`, 직접 입력 번호도 이어서 채번·중복 번호 거부·분류 변경 시 번호 유지, 등록 화면에 부여될 번호 미리보기, 기존 미입력 문서는 기동 시 자동 채번), **기타 분류 추가** — **마이그레이션 필수** `v1.43.1_policy_doc_other_category.sql` |
| [v1.43.0](release/v1.43.0/RELEASE_NOTES.md) | **보안정책관리 신설**(정보보호 관리체계 > 보안 정책 아래 — 규정·지침·가이드·절차서·매뉴얼 분류 탭, 정책 문서별 **버전(제정·개정·폐지)·개정사항을 파일 단위로 관리**, 제·개정일·시행일·승인자·개정 사유·주요 개정사항, 버전 자동 증가·중복 거부·파일 교체, 현행본 폐지 시 문서 상태 자동 폐지, 첨부 문서 **뷰어 열람**(DOC·PPT 는 PDF 변환), **승인자·관리 담당자는 등록 사용자에서 선택 또는 직접 입력**), RBAC 메뉴 키 `policy_management`(서버 검사, MANAGER 자동 부여·기존 설치 USER 는 권한관리에서 읽기 지정), 메뉴순서 저장 환경에서 **신규 메뉴가 맨 아래로 가던 문제 개선** — DB 자동 생성(마이그레이션 불필요) |
| [v1.42.3](release/v1.42.3/RELEASE_NOTES.md) | **[보안 수정]** 위협관리 추가·수정·삭제, 취약점 등록·댓글, 보안성 심의 요청, 인시던트 등록의 **권한 누락 수정**(메뉴별 권한 서버 검사, 4개 메뉴는 조회도 검사), 메뉴 화면 **직접 접근 차단**, 엑셀·CSV 내려받기 **수식 삽입(Formula Injection) 방어** — 기본 USER 의 보안성 심의 요청은 권한관리에서 쓰기 권한을 줘야 가능 |
| [v1.42.2](release/v1.42.2/RELEASE_NOTES.md) | **[보안 수정]** OWASP 자체 점검 조치 — ISMS-P 증적·월간 보안점검 쓰기/삭제 API 와 보안성 심의 첨부 교체의 **권한 누락 수정**(메뉴별 권한을 서버에서도 검사), **MFA 비밀키·SMTP 비밀번호·보안 솔루션 API 키·GitHub 토큰 암호화 저장**, 공개된 기본 키로 기동·암호화되지 않도록 **기동 점검을 백필보다 먼저 실행**(`.env.example` 기본 차단), Okta 토큰 `aud` 검증, `/app-settings` 비밀값 가림 — **마이그레이션 필수** `v1.42.2_secret_column_encryption.sql` |
| [v1.42.1](release/v1.42.1/RELEASE_NOTES.md) | **[보안 수정]** 모의훈련 악성메일 템플릿 미리보기 XSS(저장형 XSS) 취약점 패치 |
| [v1.42.0](release/v1.42.0/RELEASE_NOTES.md) | **ISMS 결함관리 신설**(정보보호 관리체계 메뉴 — ISMS-P 심사 결함을 연도별로 등록·조치 추적, 인증기준 101항목 선택·기한초과 자동 표시·조치율 요약·CSV, 연도당 **결함 조치 보고서** 1건), **보안 결함사항에 ISMS-P 결함 자동 연동**(등록·수정·삭제 즉시 반영, 출처 배지·필터, 연동 건은 읽기 전용·`원본 ›` 이동), 보안 결함사항 **필터 변경 시 목록이 갱신되지 않던 문제 수정** — **마이그레이션 필수** `v1.42.0_*.sql` |
| [v1.41.0](release/v1.41.0/RELEASE_NOTES.md) | **보안성 심의 결과 보고서(PDF)**(심의가 완료된 건을 보안 운영 > 보안성 심의 화면에서 바로 **미리보기·인쇄·다운로드** — 목록의 `보고서` 링크나 상세의 `결과 보고서` 버튼, 심의 결과 배너(승인·조건부 승인·반려)와 심의 개요·검토 결과 요약(영역별 현황표)·설계 검토 체크리스트 전 항목·심의 의견·심의자 확인란으로 구성, 심의 완료 건만 생성되며 심의 상세를 볼 수 있는 사용자면 누구나 받을 수 있음, 파일 미리보기 창에 **인쇄** 버튼 추가(뷰어가 막으면 새 탭으로 대체)) |
| [v1.40.0](release/v1.40.0/RELEASE_NOTES.md) | **ISMS-P 통제항목 매핑 일괄 다운로드·업로드**(등록된 매핑 전체를 **엑셀로 내려받고** — 매핑 1건 = 1행, 미매핑 항목도 빈 행으로 포함, 정책ID·조ID 자동 채움, `매핑목록`·`입력규칙`·`정책·조 목록(참고)` 3개 시트, 템플릿이나 내려받은 파일을 그대로 고쳐 **일괄 등록**(`.xlsx`·`.csv`) — `조 표기`를 비우면 장 전체·적으면 조 단위 매핑, 대상은 조ID → 정책ID → 제목 순 해석, 같은 제목의 장은 지침명·정책ID로 구분, **기존 매핑 대체** 옵션으로 행 삭제 편집까지 반영, 대상/등록/중복/실패 건수와 행별 실패 사유 표시) |
| [v1.39.0](release/v1.39.0/RELEASE_NOTES.md) | **에러 로그 관리 신설**(관리 메뉴, ADMIN — 프로그램 처리 중 발생한 서버 오류·화면 JS 오류·자동 작업 실패를 자동 수집, 요약 카드·최근 7일 반복 오류 Top 5, 등급·발생위치·처리상태·기간·검색어 필터, 스택트레이스 확인·복사, 처리 상태(미확인/확인중/처리완료/무시)·처리 메모 관리, 엑셀 내려받기, 보관기간 90일 초과분 매일 자동 정리), 없는 경로 요청 응답을 **500 → 404** 로 정정 |
| [v1.38.0](release/v1.38.0/RELEASE_NOTES.md) | 보안문서 **PPT·워드 미리보기**(서버가 PDF로 변환해 화면에서 바로 열람, 변환 결과 캐시·원본 삭제 시 함께 정리, 한글 폰트를 포함한 Gotenberg 변환 컨테이너 추가), **외부 연동 접속 오류를 화면에 표시**(RSS 피드별 실패 사유·법제처 연결 실패/OC 코드 오류를 대시보드·법령검토·업종 법령 검색에 그대로 안내), 보안용어집 **화면 폭에 맞춘 정의 표시**(1~4단 자동 배치·4줄 접기·전체 펼치기), ISMS-P 통제항목 매핑 **조 제목 잘림 개선** |
| [v1.37.0](release/v1.37.0/RELEASE_NOTES.md) | 보안 정책 **지침 문서(PDF·DOCX) 자동 등록** (문서 1개를 지침 > 장 > 조 구조로 나눠 등록, 목차·쪽번호·머리말 자동 제외, 미리보기 후 등록, 이미 있는 장은 본문만 갱신해 ISMS-P 조 매핑 유지), **개별 정책 문서 파일로 등록**(제목·본문 자동 채움), ISMS-P 통제항목 매핑에서 **조 번호·조 제목 검색 후 원클릭 매핑** |
| [v1.36.0](release/v1.36.0/RELEASE_NOTES.md) | ISMS-P 증적관리 **이행 가이드에 예시 증적자료명 추가** (101개 인증기준 전부에 항목당 5건·총 505건 기본 제공, 이행 가이드와 별도 필드라 가이드를 고쳐도 유지, 코드관리 `ISMS-P 101항목` 탭에서 항목별 편집, 일괄등록 Excel 참고 열·참고 시트 반영 — 기존 열 순서 유지로 이전 템플릿 호환) |
| [v1.35.1](release/v1.35.1/RELEASE_NOTES.md) | 알기쉬운 보안사례집 **사례 30개로 확대**(랜섬웨어·공용 와이파이·자료 반출·화면 잠금·스미싱·퇴사자 권한·개인정보 파기·메신저 공유·패치·오픈소스·접속기록·협력업체 계정·원격근무·개인 메일·테스트 데이터·화면 캡처·암호화와 권한·사고 신고·AI 생성 코드 등 20개 추가)와 경영진 탭 **Part 5·6 이 Part 1 앞에 표시되던 순서 오류 수정** |
| [v1.35.0](release/v1.35.0/RELEASE_NOTES.md) | **알기쉬운 보안사례집** 신설(보안 가이드 및 자료 > 보안용어집 아래 — 전 임직원용 30개 사례·경영진 보안 투자 36개 항목 2개 탭, 카드 클릭 상세 팝업·←/→ 이동·본문 통합 검색), **목록을 모니터 화면 높이에 맞게 표시**(보안정책·자산·인시던트·취약점·보안성심의·소스취약점점검·SBOM·사용자·문제은행은 자동 조정, 건수 선택 화면은 기본값만 조정), 대시보드 보안법령정보 뉴스 목록 여백 축소, ISMS-P **통제항목 × 정책 매핑을 조(條) 단위까지 세분화** — 장(章) 전체와 조를 한 통제항목에 함께 매핑, 후보 목록에서 `조 N` 버튼으로 조문 펼쳐 선택, 매핑 현황을 장 기준으로 묶어 표시(장 전체 배지·주황 조 칩·해제 버튼 분리), 조 칩 클릭 시 해당 조가 펼쳐진 상태로 미리보기, 정책 본문 수정 시 **조 레코드를 재사용**해 매핑 유지(**마이그레이션 필수** `v1.58.0_isms_article_mapping.sql`) |
| [v1.34.0](release/v1.34.0/RELEASE_NOTES.md) | 보안 정책을 **지침 > 장(章) > 조(條)** 3단 구조로 세분화하고 **조문 검색 탭** 추가(검색 범위 6종·지침/장/조 번호 필터·검색어 강조·조문 재등록), 정책 상세 **조문별 보기**, ISMS-P 증적 팝업 **이전/다음 항목 이동**(←/→ 키·필터 순서 유지), 통제항목 매핑 **정책 후보 10건 제한 해제**와 지침명·장 제목 검색 |
| [v1.33.1](release/v1.33.1/RELEASE_NOTES.md) | 사용자 매뉴얼 화면 캡처를 v1.33.0 변경분(위험평가 카테고리·대상자산유형 컬럼, 모의훈련 신고 열·새로고침, 훈련별 엑셀 버튼, 보안문서 첨부 안내)으로 갱신하고 **운영 배포 시 주의사항**(DB 백업·마이그레이션 선적용·nginx 변경 시 frontend 재빌드·업로드 한도 양쪽 조정·롤백 한계)을 업그레이드 절에 추가 |
| [v1.33.0](release/v1.33.0/RELEASE_NOTES.md) | 위험평가·위험 처리 계획에 위협 **카테고리·대상자산유형** 표시(마이그레이션 필수), 모의 악성메일 훈련 **신고 집계 동작**(신고 링크 추적·`{REPORT_URL}`·신고 완료 안내 페이지)과 훈련 상태 새로고침, 교육·훈련 결과와 재해복구·BCP 훈련의 **훈련별 엑셀 내려받기**, 보안문서 **대용량 PPT 업로드 실패 수정**(업로드 타임아웃 해제·한도 100MB·실패 사유 표시·PowerPoint 계열 확장자 확대) |
| [v1.32.2](release/v1.32.2/RELEASE_NOTES.md) | 대시보드 **법령 개정 위젯**이 일부 법령 조회 실패를 "개정 없음"으로 오인 캐시(12시간)해 목록에서 계속 빠지던 문제 수정 |
| [v1.32.1](release/v1.32.1/RELEASE_NOTES.md) | 법제처 Open API **연결 테스트** 버튼 추가, 설정값 공개 API(`/public/app-settings`) 민감정보 노출 차단 |
| [v1.32.0](release/v1.32.0/RELEASE_NOTES.md) | **화면 넓게 보기**(좌측 메뉴 접기 — « 버튼·왼쪽 가장자리 » 탭·`Ctrl+\`·환경설정 스위치), 브라우저 탭 제목에 설정 로고 텍스트 적용(개인 설정이 DB 설정을 가리던 버그 수정), 사용자 매뉴얼 화면 캡처 전면 갱신(36개 교체·8개 신규) |

```bash
# 빠른 시작
git clone https://github.com/monosun/ksecportal.git
cd ksecportal
docker compose up -d --build
```

브라우저에서 **http://localhost** 접속  
기본 관리자: `secportal@monosun.com` / `Ksecurity!!!` (최초 로그인 시 비밀번호 변경 필요)

---

## 주요 기능

| 모듈 | 기능 요약 |
|------|-----------|
| **보안 정책** | Markdown 작성, 지침 &gt; 장 &gt; 조 세분화·조문 검색, **지침 문서(PDF/DOCX) 자동 등록**, **개별 정책 문서 파일 등록**, 카테고리·버전 관리, 수신 확인, 배포 워크플로, 엑셀 일괄 등록, PDF/CSV 다운로드 |
| **취약점 관리** | CVE/CVSS 등록, 심각도·상태 추적, 담당자 배정, 댓글, 기한 알림, 엑셀 일괄 등록, CSV 다운로드, **NVD API 자동 조회(CVE ID 입력 시 CVSS 점수·심각도·설명 자동 입력, NVD 링크)** |
| **위협 관리** | 위협 카탈로그 CRUD, 위협 유형·발생 가능성·영향도·위험 점수 관리, **대상 자산유형 복수 지정(코드관리 ASSET_TYPE 값, 기본 140개 항목 자산분류 기준 사전 할당)**, **Excel 다운로드(전체/검색결과)**, 색상 코드 위험도 표시, **기본 위협항목 추가(140개 Master Risk Register 일괄 로드, 중복 체크)**, **컬럼별 인라인 필터(이름·유형·카테고리·대상 자산유형·발생가능성·잠재영향·위험수준·수정일), 결과 건수 요약, 필터 초기화** |
| **위험평가** | 자산×위협 카르테지안 곱 전수 자동생성(차수 추가 시 1클릭), 위험 등급 자동 계산(발생가능성×영향도), 위험 처리 방안 결정(**수용·감소·회피·이전 4종 일괄처리**), 스냅샷 격리(자산·위협 변경에 영향 없음), 페이지네이션(10/20/50/100건), **엑셀 다운로드(전체 요약 시트 + 자산별 개별 시트, 위험등급 셀 색상 자동 적용)**, **위험수용 기준 점수 설정(수용 기준 이하 자동선택·일괄처리)**, **체크박스 전체/개별 선택**, **검색 필터(자산·위협·취약점·등급·처리방법·위험점수 범위)**, 요약 카드 차수 전체 기준 고정 |
| **위험처리 계획** | 위험평가 **완료 차수**의 처리방법 '감소' 항목을 연동해 조치 계획 수립(조치계획·담당자·완료기한·진행률·상태), **연도/차수별 스냅샷**, 진행률 프로그레스바, 상태 탭·검색 필터·페이지네이션 |
| **ISMS-P 통제항목 매핑** | 도메인·통제항목 2패널 레이아웃, ISMS-P 인증기준 직접 매핑 관리 |
| **보안 인시던트** | 8가지 유형, 5단계 상태 추적, 대응 타임라인, 엑셀 일괄 등록, PDF 다운로드 |
| **자산 관리** | IT 자산 인벤토리, 온프레미스+클라우드(AWS/GCP/Azure) 통합, 13가지 유형, 환경·중요도 분류, 월 비용·계약 만료·점검 일정 관리, PDF/CSV 다운로드, **ISMS-P 자산식별 기준(자산유형 6종·기밀성/무결성/가용성 개별 등급·개인정보 포함 여부·보안관리 대상·연계 시스템·운영중/중지/폐기 상태 관리)**, **자산유형별 현황·유형 단위 일괄 삭제**, **자산 시점(스냅샷) 이력(저장 시점 자산 목록 보관)**, 등록/수정/상세 팝업 UX |
| **SBOM 관리** | **CycloneDX 1.5 표준 기준** 소프트웨어(SW명+버전)별 구성요소 관리(type·group·name·version·PURL·SPDX 라이선스), **CycloneDX JSON 내보내기/가져오기(syft·cdxgen·trivy 등 SCA 도구 산출물 호환)**, 엑셀 템플릿 일괄등록(동일 SW 자동 병합·재업로드 시 중복 없이 갱신), SW 자산 등록 시 SBOM 맵핑(자산유형 SW 선택 시 등록된 SW 선택), 자산 상세에 맵핑 SW·라이브러리 수 표시 |
| **보안이벤트 관리** | 방화벽·IDS/IPS·WAF·SIEM·EDR 등 10종 보안솔루션 연동, 이벤트 실시간 모니터링, 심각도 필터, 30초 자동 새로고침 |
| **공격 탐지(자동화·AI)** | 포탈 자체를 노리는 자동화 도구·AI 에이전트 공격 탐지 — **허니팟**(공격 도구 경로·robots.txt/숨김 링크 미끼 경로), **LLM 에이전트 미끼 지시문**(프롬프트 인젝션 미끼를 따르면 에이전트로 확인), **허니토큰·미끼 계정**, **행위 점수**(속도·간격 균일성·404/403 열거·오류 후 즉시 재시도·429 초과·도구/AI 크롤러 UA), **IP 단위 로그인 차단**(크리덴셜 스터핑), 심각 등급 **IP 자동 차단**·허용 목록, 메일·Slack·수신함 알림, 침해사고 전환, 관리자 MFA 필수 옵션 |
| **로그 통합관리** | 개인정보처리시스템·AD·NAC·망연계 로그 조회(연동 준비), 날짜·결과 필터, 통합검색 UI |
| **IT 및 정보보호 교육** | 코스 관리, 객관식 퀴즈(한 문항씩 풀이·진행률 바·문항 번호 점프·미답변 안내), **퀴즈 오답 리뷰(내가 선택한 답·정답·해설 표시)**, **문제은행(분류·난이도·키워드 검색, 엑셀 일괄 업로드, 난이도별 랜덤 출제, 기본 샘플 문항)**, **교육·훈련 결과 화면(교육 이수 현황·모의훈련 결과·재해복구 BCP 훈련 결과 탭)**, 이수율·점수 추적 |
| **모의 악성메일 훈련** | 피싱 이메일 템플릿 CRUD(HTML 편집·변수 치환), 발송대상 관리, 캠페인 생성·실시·완료·취소, 클릭/열람/신고 실시간 추적, **발송 처리 결과 로그(대상별 성공/실패·실패 사유·발송/열람/클릭 시각)**, 결과 통계 대시보드 |
| **비상연락망** | 상황별 연락 계통 관리 — 연락 그룹(내부 조직·외부 기관·협력사) + 연락 순서(1차·2차…)·비상 시 역할·24시간 연락 가능 여부, **기본 연락 계통 6종**(침해사고/개인정보 유출/재해복구/경영진 보고/외부 기관/협력사)과 **외부 신고기관 연락처 4건**(KISA 118·경찰청 182·국정원 111) 자동 시드, 이름·소속·역할 통합 검색, 휴대전화·이메일 **저장 시 암호화 + 목록 마스킹**(비상 대응 목적상 **MANAGER도 마스킹 해제 가능**·해당 화면에서만 유효·감사로그 기록), 사무실 대표번호는 원문 표시로 즉시 전화 연결 |
| **재해복구·BCP 훈련** | 재해 시나리오 관리(재해 유형·난이도·상황 설정·목표 RTO/RPO·대응 단계), **기본 시나리오 예제 7종**(정전·랜섬웨어·DB 장애 DR 전환·클라우드 리전 장애·사옥 화재·ISP 장애·개인정보 유출), 훈련 등록·시작·단계별 수행 결과 기록(성공/부분/실패·실제 소요시간)·완료 처리, 달성률 자동 산출 및 적합/보완필요/부적합 판정, 목표 대비 실제 RTO 달성 여부, 총평·개선사항 관리 |
| **ISMS-P 증적관리** | 101개 인증항목(관리체계·보호대책·개인정보 3개 섹션), 연도별 증적 CRUD, 준수 상태 4단계, CSV 다운로드, PDF 다운로드, 엑셀 일괄 등록, **다른 항목 증적 파일 참조 등록(파일 중복 업로드 없이 재사용)** |
| **ISMS 결함관리** | ISMS-P 심사 결함(부적합)을 **연도별**로 관리 — 결함번호·심사구분(최초/사후/갱신/내부)·결함구분(결함/권고/개선)·중요도·인증기준(101항목 선택) + 결함내용·원인·조치계획·조치내용·재발방지대책·조치기한·담당자, 조치상태 4단계(미조치/조치중/조치완료/보류)와 기한초과 자동 표시, 첨부파일, **연도별 결함 조치 보고서 1건**(심사개요·총평·보고서 본문·종합의견·원본 첨부), 요약 카드(조치율)·CSV 다운로드 |
| **월간 보안점검** | 정보보호의 날 기준 32개 표준 점검 항목, 년월 네비게이션(←→), 우선순위(상·중·하)·구분 필터, 완료율 프로그레스바, 결과 원클릭 토글, 항목 CRUD, **담당자 지정(사용자 검색·직접입력)**, **증적 파일 관리(파일 첨부·다운로드)**, **기본 항목 불러오기 초기화 경고·중복 체크**, **이전 월 항목 복사(결과는 미완료로 초기화·담당자 승계)** |
| **소스 취약점 점검 (SAST)** | GitHub 저장소 대상 4개 카테고리 통합 점검 — 의존성(Dependabot)·코드(Code scanning)·시크릿(Secret scanning) 알림 + **내장 OWASP Top 10:2021 정적분석**(저장소 tarball 직접 분석, 별도 활성화 불필요), 심각도·OWASP/CWE 분류·파일·라인 위치·GitHub 링크, 점검 이력 저장, **PDF 보고서(가로 A4·심각도/카테고리 분포·전체 발견 목록)**, **CWE 설명 팝업**(무엇인가/위험/조치·MITRE 링크), **오탐 억제 주석 `// sast:ignore 사유`** |
| **보안성 심의** | 신규 구축·변경 시스템의 설계 단계 보안 검토 — 요청 접수 → 검토중 → 심의 완료(승인/조건부 승인/반려), 심의 구분 4종(신규구축·변경/고도화·외부연계·폐기), 개인정보 처리·인터넷 공개 여부, 설계서 첨부, **기본 검토 체크리스트 20항목 자동 생성**(인증·권한/접근통제/암호화/개인정보/로그·감사/개발보안/운영·보안설정), 항목별 적합·부적합·해당없음 판정과 의견, **미검토 항목 잔여 시 결과 등록 차단**, 현황 카드 클릭 필터·검토 진행률·부적합 건수 |
| **운영현황관리** | 정보보호·개인정보보호 관리체계의 **연간 운영 점검표**(ISMS-P 운영현황표 서식) — 구분·점검기준·주기·보안적용 실적(산출물)·책임자·실무자 + **1~12월 계획/이행 매트릭스**, 연도별 구성·관리(← 연도 →), **기본 항목 불러오기**(코드 관리에서 관리하는 기본항목 원본 — 정보보호 45개·개인정보보호 10개 초기 제공), **항목 추가 시 기본항목 선택·자동 입력 또는 직접 입력**, **전년도 구성 복사**(계획 승계·실적 초기화), 월 칸 원클릭 이행 토글(계획 ○ / 이행 ● / 계획 외 수행 ▲), 이행률·미이행·계획 외 수행·월별 계획 대비 이행 막대 요약 |
| **대시보드** | 위험현황(5×5 히트맵·등급별 통계·고위험 항목), 취약점 현황(심각도 바차트·기한초과 목록), 인시던트 현황(월별 추이·최근 5건), ISMS-P 이행률(코닉 게이지·도메인별 진행바), 증적 제출 현황(도메인별 제출/미제출 테이블), **KRCERT RSS 위젯(취약점 정보·보안공지 탭, 최근 7일치)** — **실 DB 데이터 실시간 반영** |
| **감사 로그** | 모든 주요 액션 자동 기록, IP 주소 자동 캡처, 날짜·시간 범위 검색, 관리자 조회 |
| **에러 로그 관리** | 프로그램 처리 중 발생한 오류(서버 예외·화면 JS 오류·스케줄러 실패) 자동 수집, 등급·발생위치·처리상태·기간·검색어 필터, 반복 오류 Top 5, 스택트레이스 확인·복사, 처리 상태(미확인/확인중/처리완료/무시)·메모 관리, 엑셀 내려받기, 보관기간(기본 90일) 초과분 자동 정리 |
| **코드 관리** | 부서·분류 등 공통 코드 그룹/값 관리 (ADMIN), 회원가입 부서 드롭다운 연동, **월간 점검·위협 기본·위협 유형별 목록 20행 페이지네이션**, **개인정보 분류별 항목 코드 초기 데이터(13개 분류·74개 항목: 기본 식별정보·연락처·신분증·단말기·결제·신용·서비스이용·위치·복지·번호이동·미성년자대리인·마케팅·민감정보)** |
| **사용자 관리** | 계정 추가·삭제·역할 변경, 이메일 승인 워크플로우, 계정 엑셀 일괄 등록, CSV/PDF 다운로드 |
| **알림 / 수신함** | 이메일·Slack·Both·수신함 방식 승인 알림, 기한 초과 취약점 자동 알림(스케줄러), **수신함 비우기** |
| **공지사항** | ADMIN 공지 등록·수정·삭제, 노출 여부(active)·상단 고정(pinned) 관리, 일반 사용자에게는 활성 공지만 노출 |
| **도움말** | 앱 내 웹 매뉴얼 뷰어 — `docs/user-manual.md` 를 빌드 시 정적 배포해 목차·검색으로 열람 |
| **메뉴 순서 관리** | 좌측 네비게이션 상위 그룹·하위 메뉴 순서 변경, 상위 메뉴 추가·삭제·이름변경, 하위 메뉴 그룹 간 이동 (app_settings `menu_order` 저장) |
| **리포트** | 전 메뉴 PDF/CSV, 한/영 파일명·헤더 자동 전환 |
| **보안용어집** | 보안 실무·교육 용어 **178개 / 20개 분류** 기본 제공, **엑셀 일괄등록**(템플릿·덮어쓰기 옵션), 한글·영문·약어·분류·의미·관련 키워드 **통합 검색**, 분류 필터(분류별 건수), **약어 색인**(AAA·MFA·SIEM 등 87개), 키워드 태그 클릭 재검색, 분류별 그룹 목록, **화면 폭에 맞춘 정의 표시**(모니터 폭에 따라 1~4단 자동 배치, 긴 정의 4줄 접기·더보기·전체 펼치기) — 내용은 코드 관리 > 용어집 탭에서 관리 |
| **알기쉬운 보안사례집** | 어려운 보안 개념을 실제 업무 상황으로 풀어 놓은 사례 모음 — **전 임직원용 30개 사례**(피싱·비밀번호 재사용·MFA·세션 탈취·권한 분리·인증과 인가·API Key·로그 속 개인정보·SQL 인젝션·생성형 AI·랜섬웨어·공용 와이파이·자료 반출·공유설정·화면 잠금·스미싱·퇴사자 권한·개인정보 파기·메신저 공유·패치·오픈소스·접속기록·협력업체 계정·원격근무·개인 메일·테스트 데이터·화면 캡처·암호화와 권한·사고 신고·AI 생성 코드)와 **경영진 보안 투자 36개 항목**(투자 질문 15선·예산 확보 7원칙·인력 확보 논리·이사회 1페이지 템플릿) 2개 탭, 카드 클릭 시 상세 팝업(←/→ 앞뒤 이동), 제목·본문 통합 검색. 본문은 `docs/security-cases-*.md` 가 원본(DB 사용 안 함) |
| **관련 사이트** | 보안·개인정보 참고 사이트를 등록해 **각 사이트 최신 게시물을 카드로 모아 조회**(사이트당 최대 5건), **RSS/Atom 자동 탐색**·피드가 없으면 사이트 소개문(og 메타) 수집, EUC-KR·`dc:date`·meta refresh 대응, **매일 자동 수집**(기본 07:10)·전체/개별 새로고침, 사이트명·주소·설명·게시물 통합 검색, 분류 필터, 기본 사이트 15개 제공, 등록·수정·삭제(MANAGER+) |
| **보안문서 관리** | 보안 가이드·정책서·절차서 등 8종 문서 관리, 버전 이력 보관, 파일 첨부·다운로드, 카테고리·키워드 검색, **검색 대상 선택(제목·내용·파일명·버전·제작기관)**, **제작기관 입력(코드관리 SEC_DOC_ORG 선택 또는 직접 입력)**, **파일 미리보기**(PDF·이미지·엑셀/CSV·텍스트는 화면에서 바로, **PPT·워드는 서버에서 PDF로 변환**해 표시 — 변환 결과 캐시) |
| **법령준수관리** | 업종별 적용 법령 카탈로그(21개 업종·77개 법령), **법령검토(법제처 Open API 실시간 전체 조문 조회·행정규칙 포함)**, 조문별 검토의견 작성, **검토이력(선택 법령 전체 세션 단위·조문 스냅샷·이전 검토 대비 변경 조문 빨간색 표시)**, Excel 검토 보고서(표지·법령정보·법령별 시트, 변경 조문 빨간색·[신설]/[변경] 마커) |
| **설정관리** | 보안 설정(로그인 잠금), Okta SSO, AI LLM 연동(OpenAI/Claude/Ollama), 업종 설정(업종 내 개별 법령 선택·**법령/고시 검색 추가**), 법제처 API 키, **회사정보 등록(회사명·대표자·홈페이지·연락처·주소·소개 — PDF/Excel 보고서에 자동 반영)** |
| **개인정보보호 — 수탁사 관리** | 개인정보 처리 수탁사 CRUD(수탁사명·사업자번호·대표자·위탁업무·**재수탁사**·계약기간·담당자 정보), **개인정보처리방침에서 수탁사 일괄등록(방침 URL의 위탁 표에서 수탁사·위탁업무·재수탁사 자동 추출 → 팝업에서 확인·수정 → 선택 항목 일괄 등록, 기존 등록분 중복 자동 제외)**, 수탁사별 점검 이력 관리(점검일·점검자·상태·결과), 점검별 증적 파일 업로드·다운로드·삭제 |
| **개인정보보호 — 수탁사 점검** | 점검항목 관리(기본 20개 템플릿 일괄 로드·CRUD), 연도별·수탁사별 점검 실시(통과/미흡/해당없음/미점검 4단계), 진행률 바, 기본 점검항목과 운영 점검항목 동기화 |
| **개인정보보호 — 처리현황·파일관리** | 개인정보 처리업무 등록(처리부서·목적·항목·보유기간·처리근거·처리시스템·업무흐름도·라이프사이클), **개인정보 흐름도**(업무별 라이프사이클 강조·업무흐름 단계 그래프·나가는 제공처), **전체 흐름 지도**(처리업무 → 시스템·파일 → 제공처, 미연결 파일·제공 누락 점검), 개인정보파일대장(DB 테이블·담당부서·민감정보/고유식별정보 포함 여부·보유 건수) |
| **개인정보보호 — 수집·이용/제공** | 수집동의서 버전관리(필수·선택 구분·이용목적·처리근거·개정본 생성), 제3자 제공·공동이용·국외이전 관리(제공받는 자·항목·목적·근거·계약, 위탁과 별도) |
| **개인정보보호 — 보유기간·파기** | 보유기간 만료·삭제 예정 추적(만료 D-day·연장사유·자동알림), 파기계획·승인·이력·증적, **파기완료 시 연계된 보유기간 항목 자동 파기완료 전이** |
| **개인정보보호 — 영향평가(DPIA)** | 영향평가 대상 선정·체크리스트·위험도(높음/보통/낮음)·개선계획·완료보고, 공공기관 PIA 및 민간 자체 영향평가 |
| **개인정보보호 — 유출관리** | 유출사고 등록, **신고기한 자동 산정(인지 후 72시간)·경과 경고**, 정보주체 통지, 관계기관 신고, 조사결과·재발방지 (보안 인시던트와 별도 운영) |
| **개인정보보호 — 정보주체 권리행사** | 열람·정정·삭제·처리정지·동의철회 접수·처리결과, **SLA 자동 산정(요청일 + 10일)·기한 초과 표시** |
| **개인정보보호 — 보호조치 관리** | 접근권한 점검·권한회수·암호화 적용현황·접속기록 점검결과·출력물 관리·반출관리·휴면계정 관리 (관리현황 중심) |
| **개인정보보호 — 현황보고서** | 경영진·ISMS-P 심사용 자동 집계 — 처리현황·개인정보파일·수탁사·제3자 제공·보유기간·파기·권리행사·유출사고·법령 준수현황 9개 영역 |
| **Okta SSO** | OAuth2 PKCE 방식 Okta 연동(클라이언트 시크릿 불필요), 기존 이메일 계정 자동 연동(okta_id 매핑), 신규 사용자 자동 프로비저닝(USER 역할), 관리자 환경설정 UI(활성화 토글·Client ID·Issuer·Redirect URI·연결 테스트), DB 또는 env var(OKTA_ENABLED) 설정 |
| **RBAC 권한관리** | 메뉴별 읽기·쓰기·삭제 권한 설정, **기본 역할(ADMIN·MANAGER·USER) 권한 표시·수정**(MANAGER·USER 편집 가능·ADMIN 고정·역할별 계정 수 표시), Role 생성·사용자 배정, 기본 역할 + 다중 Role 권한 합산(OR), 메뉴 표 전체 선택/해제 |
| **MFA / 보안 설정** | TOTP 기반 2단계 인증(Google Authenticator 호환), 로그인 실패 잠금(지수 백오프), ADMIN 전용 최대 실패 횟수·잠금 시간 설정 |
| **세션 타임아웃** | ADMIN에서 분 단위 만료시간 설정(5~1440분), 만료 2분 전 경고 모달(카운트다운·연장·로그아웃), JWT exp 클레임 기반 정확한 타이머 |
| **비밀번호 정책** | 최초 로그인 강제 변경(관리자 설정 계정), 강도 규칙 일관 적용(8자 이상·대소문자·숫자·특수문자 각각 포함), 프론트·백엔드 이중 검증 |
| **정보보호위원회** | 연도별·회차별(제1회·제2회…) 회의 관리, 상태(예정/완료/취소), 안건·회의록·기타 파일 첨부·다운로드 |
| **내부감사** | 연도별 감사 등록, 점검대상(시스템·서비스) 단위 점검항목 관리, 결과(양호/취약/해당없음)·발견사항·조치사항 기록, 감사 보고서 파일 첨부 |
| **보안 결함사항** | **ISMS 결함관리에서 자동으로 가져온 ISMS-P 심사 결함 + 그 외 보안결함**을 한 화면에서 관리 — 출처 배지·필터(ISMS-P 결함/직접 등록), 가져온 건은 원본 변경 시 함께 갱신·삭제되며 이 화면에서는 읽기 전용(`원본 ›` 로 ISMS 결함관리 이동), 그 외 결함은 직접 등록. 위험도(4단계)·처리상태 추적, 인증기준 코드·시정조치 계획·조치기한 관리, 증적 파일 첨부 |
| **백업 관리** | DB 전체 데이터 AES-256-GCM 암호화 백업(PBKDF2 키 파생), 즉시 다운로드·서버 저장 선택, 암호화 파일 복원(비밀번호 검증), 정기 백업 Cron 스케줄(활성화/비활성화), 보관 개수 자동 정리, 백업 이력 조회 |
| **UI 커스터마이징** | 6가지 컬러 테마(Monosun 포함), 폰트·글자 크기·사이드바 스타일·로고 설정 |
| **다국어** | 한국어 / 영어 전환 (vue-i18n) |

---

## 빠른 시작

### 사전 요구사항

- Docker Desktop 4.x 이상 (Docker Compose v2 포함)

### 실행

```bash
git clone https://github.com/monosun/ksecportal.git
cd ksecportal
docker compose up -d --build
```

브라우저에서 **http://localhost** 접속

**기본 관리자 계정**

| 항목 | 값 |
|------|----|
| 이메일 | `secportal@monosun.com` |
| 초기 비밀번호 | `Ksecurity!!!` |

> 최초 로그인 시 비밀번호 변경을 강제합니다. 새 비밀번호는 8자 이상이며 대·소문자·숫자·특수문자를 각각 포함해야 합니다.

> **주의** 프로덕션 배포 전 반드시 `.env`의 `JWT_SECRET`, `DB_ROOT_PASSWORD`, `DB_PASSWORD`를 변경하세요.

### 업그레이드

```bash
git pull
docker compose down
docker compose up -d --build
```

#### 운영 배포 시 주의사항

업그레이드 전 아래 항목을 확인하세요. **버전 건너뛰기 업그레이드는 지나친 버전의 마이그레이션을 순서대로 모두 적용해야 합니다.**

| 확인 | 내용 |
|------|------|
| **① 백업 우선** | 배포 전 DB를 먼저 백업합니다. `docker compose exec -T db mysqldump -usecportal -p<비밀번호> secportal > backup_$(date +%F).sql` — 마이그레이션은 되돌리는 스크립트를 제공하지 않습니다. |
| **② DB 마이그레이션 수동 적용** | `spring.jpa.hibernate.ddl-auto: update` 는 **테이블·컬럼 추가만** 합니다. 제약·ENUM 변경과 데이터 백필은 자동 반영되지 않으므로 릴리즈 노트에 "마이그레이션 필수"가 있으면 `db/migration/*.sql` 을 **백엔드 재기동 전에** 적용하세요.<br>`docker compose exec -T db mysql -usecportal -p<비밀번호> secportal < db/migration/vX.Y.Z_*.sql` |
| **③ 기존 볼륨은 `db/init` 을 다시 실행하지 않음** | `db/init/*.sql` 은 **빈 볼륨(신규 설치)** 에서만 실행됩니다. 운영 인스턴스에는 반드시 `db/migration` 을 적용해야 합니다. |
| **④ nginx 설정 변경 시 frontend 재빌드** | `nginx/nginx.conf` 는 frontend 이미지에 복사됩니다. 업로드 용량·타임아웃 등 설정이 바뀐 릴리즈는 `docker compose build frontend` 없이 `up -d` 만 하면 반영되지 않습니다. |
| **⑤ 업로드 한도는 두 곳을 함께** | 첨부 용량은 nginx `client_max_body_size` 와 백엔드 `spring.servlet.multipart.max-file-size`(환경변수 `MAX_FILE_SIZE`) **양쪽이 같아야** 합니다. 한쪽만 올리면 큰 파일이 413 또는 원인 불명 오류로 실패합니다. |
| **⑥ 시더는 "비어 있을 때만"** | 기본 데이터 초기화기(`ApplicationRunner`)는 대상 테이블이 비어 있을 때만 시드합니다. 신규 기본 항목이 추가된 릴리즈에서 기존 데이터가 있으면 자동 반영되지 않으므로, 필요하면 코드 관리 화면에서 직접 추가하세요. |
| **⑦ 배포 후 확인** | `docker compose logs backend --tail 50` 으로 기동 완료(`Started SecPortalApplication`)를 확인하고, 브라우저는 **하드 새로고침(Ctrl+Shift+R)** 합니다. 자산 파일명이 해시라 새로고침 없이는 이전 화면이 남습니다. |
| **⑧ 비밀 값 점검** | 기동 로그의 `[보안점검]` 경고(기본 `JWT_SECRET`·`JASYPT_ENCRYPTOR_PASSWORD`·샘플 DB 비밀번호)가 남아 있으면 운영에서 반드시 교체하세요. 개인정보 컬럼 암호화 키는 **분실 시 복구 불가**입니다. |

> 롤백은 이전 태그로 이미지를 다시 빌드해 되돌릴 수 있지만, **이미 적용된 DB 마이그레이션은 함께 되돌아가지 않습니다.** 스키마가 바뀐 릴리즈에서 롤백이 필요하면 ①의 백업으로 복원하세요.

---

## 기술 스택

| 레이어 | 기술 |
|--------|------|
| **Frontend** | Vue 3, Vite 8, Pinia 4, Tailwind CSS 4, vue-i18n, Chart.js, Axios |
| **Backend** | Spring Boot 4.2.0, Spring Security 7.2 (JWT), Spring Data JPA, Hibernate 7.4, Jackson 3, jasypt 5.0.0 |
| **Runtime** | Java 21 (Temurin JRE 21.0.13.1+2 고정, 빌드는 Gradle 8.14 + JDK 17 / `sourceCompatibility 17`) |
| **Database** | MySQL 8.4 LTS |
| **인프라** | Docker Compose, Nginx (reverse proxy + SPA fallback), Node 24 (프론트 빌드), Gotenberg 8 (LibreOffice 문서 → PDF 변환, 보안문서 미리보기용) |
| **폰트** | Inter, Noto Sans KR (Google Fonts), Pretendard |

---

## 역할(Role) 정의

| Role | 권한 |
|------|------|
| **ADMIN** | 전체 조회·생성·수정·삭제, 사용자 관리, 감사 로그, 코드 관리, RBAC 권한관리, 리포트 |
| **MANAGER** | 정책·취약점·인시던트·자산·보안이벤트·보안문서 생성·수정, 리포트 다운로드 |
| **USER** | 조회, 정책 수신 확인, 취약점·인시던트 등록, 교육 이수 |

> 위 표는 기본값입니다. **RBAC 권한관리 > 기본 역할 권한**에서 MANAGER·USER가 볼 메뉴를 직접 조정할 수 있고,
> 커스텀 Role을 배정하면 권한이 합산(OR)됩니다. ADMIN은 항상 전체 권한입니다. (ADMIN 설정)

---

## 환경변수

| 변수 | 기본값 | 설명 |
|------|--------|------|
| `DB_ROOT_PASSWORD` | `rootpassword` | MySQL root 비밀번호 |
| `DB_USER` | `secportal` | 앱 DB 사용자 |
| `DB_PASSWORD` | `secportal123` | 앱 DB 비밀번호 (MySQL 컨테이너 초기화용 — 평문) |
| `DB_PASSWORD_ENC` | — | 백엔드가 쓸 DB 비밀번호의 `ENC(...)` 암호문 (설정 시 `DB_PASSWORD` 보다 우선) |
| `JWT_SECRET` | (내장) | 최소 32자 비밀키 |
| `JWT_SECRET_ENC` | — | JWT 시크릿 `ENC(...)` 암호문 (설정 시 우선) |
| `MAIL_PASSWORD_ENC` | — | 메일 비밀번호 `ENC(...)` 암호문 (설정 시 우선) |
| `JWT_EXPIRATION` | `86400000` | 토큰 유효시간 (ms) |
| `MAIL_HOST` | `smtp.gmail.com` | SMTP 서버 |
| `MAIL_PORT` | `587` | SMTP 포트 |
| `MAIL_USERNAME` | — | 발신 이메일 (Gmail 권장) |
| `MAIL_PASSWORD` | — | Gmail 앱 비밀번호 (비어 있으면 발송 생략) |
| `APP_BASE_URL` | `http://localhost:8080/api` | 이메일 링크 기준 URL (설정관리 > 시스템 설정의 "이메일 발송 링크 도메인 주소"가 등록되어 있으면 그 값이 우선) |
| `CORS_ALLOWED_ORIGINS` | `http://localhost,http://localhost:80` | CORS 허용 출처 |
| `JASYPT_ENCRYPTOR_PASSWORD` | `dev-local-key` | 설정값 암호화 마스터 키 (모든 `ENC(...)` 복호화, 16자 이상 권장) |
| `JASYPT_ENCRYPTOR_PASSWORD_FILE` | — | 마스터 키를 담은 파일 경로 (docker secret 등, 지정 시 파일 값 사용 — 권장) |
| `PI_ENCRYPTION_KEY_PREVIOUS` | — | 키 교체 때만 이전 키(개인정보 전용 키가 없으면 이전 `JASYPT_ENCRYPTOR_PASSWORD`)를 지정 — 기동 시 암호문을 현재 키로 재암호화, 로그의 "복호화 불가 0건" 확인 후 비울 것 |
| `SECURITY_FAIL_ON_INSECURE_SECRETS` | `.env.example`: `true` · 미지정: `false` | `true` 면 공개된 기본 키·샘플 비밀번호·짧은 키가 남아 있을 때 백엔드 기동 중단(개인정보 암호화·백필보다 먼저 점검) |
| `OKTA_ENABLED` | `false` | Okta SSO 활성화 여부 (DB 설정 없을 때 폴백) |
| `OKTA_CLIENT_ID` | — | Okta 애플리케이션 Client ID |
| `OKTA_ISSUER` | — | Okta 도메인 (예: `https://dev-xxx.okta.com/oauth2/default`) |
| `OKTA_REDIRECT_URI` | `http://localhost/auth/okta/callback` | Okta 리다이렉트 URI |

---

## API 엔드포인트 요약

모든 API는 `/api` prefix. 인증 API 제외 JWT Bearer 토큰 필요.  
전체 스펙은 [docs/api.md](docs/api.md) 참고.

```
# 인증
POST   /api/auth/login
POST   /api/auth/register
GET    /api/auth/me
POST   /api/auth/refresh              # 세션 연장 (새 JWT 발급)

# 앱 설정
GET    /api/public/app-settings       # 전체 설정 조회 (인증 불필요)
PUT    /api/admin/app-settings/{key}  # 설정값 변경 (ADMIN)

# 보안 정책
GET    /api/policies                      # 목록 (status, category, keyword 필터)
POST   /api/policies                      # 생성 (MANAGER+)
GET    /api/policies/:id
PATCH  /api/policies/:id                  # 수정 (MANAGER+)
DELETE /api/policies/:id                  # 삭제 (ADMIN)
POST   /api/policies/:id/acknowledge      # 수신 확인
GET    /api/policies/articles             # 조문 검색 (지침·장·조·제목·본문 필터)
GET    /api/policies/articles/facets      # 검색 필터용 지침 > 장 목록
GET    /api/policies/:id/articles         # 해당 장의 조 목록
POST   /api/policies/articles/resync      # 조문 재등록 (MANAGER+)
POST   /api/policies/documents/extract    # 문서 파일에서 제목·본문 초안 추출 (MANAGER+, 저장 안 함)
POST   /api/policies/documents/import     # 지침 문서를 장별 정책으로 등록 (MANAGER+, dryRun 미리보기)

# 취약점
GET    /api/vulnerabilities               # 목록 (status, severity, keyword 필터)
GET    /api/vulnerabilities/stats         # 상태·심각도별 통계
POST   /api/vulnerabilities
GET    /api/vulnerabilities/:id
PATCH  /api/vulnerabilities/:id           # (MANAGER+)
DELETE /api/vulnerabilities/:id           # (ADMIN)
GET    /api/vulnerabilities/:id/comments
POST   /api/vulnerabilities/:id/comments

# 보안 인시던트
GET    /api/incidents                     # 목록 (keyword, severity, status, type 필터)
POST   /api/incidents
GET    /api/incidents/:id
PATCH  /api/incidents/:id                 # (MANAGER+)
DELETE /api/incidents/:id                 # (ADMIN)

# 자산 관리
GET    /api/assets                        # 목록 (keyword, type, criticality, cloudProvider, environment, active, status 필터)
POST   /api/assets                        # (MANAGER+)
GET    /api/assets/:id
PATCH  /api/assets/:id                    # (MANAGER+)
DELETE /api/assets/:id                    # (ADMIN)
GET    /api/assets/types/stats            # 자산유형별 자산 수 (MANAGER+)
DELETE /api/assets/by-type                # 유형 단위 일괄 삭제 (ADMIN)
GET    /api/assets/snapshots              # 시점(스냅샷) 이력 목록 (MANAGER+)
POST   /api/assets/snapshots              # 현재 자산 목록을 시점으로 저장 (MANAGER+)
GET    /api/assets/snapshots/:id/items    # 특정 시점의 자산 목록 (MANAGER+)
DELETE /api/assets/snapshots/:id          # 시점 이력 삭제 (ADMIN)

# SBOM 관리
GET    /api/sbom/software                 # SW 목록 (keyword 필터, 페이징)
GET    /api/sbom/software/all             # SW 전체 간략 목록 (자산 맵핑용)
GET    /api/sbom/software/:id             # SW 상세 (라이브러리 목록 포함)
POST   /api/sbom/software                 # SW 등록 (MANAGER+)
PATCH  /api/sbom/software/:id             # SW 수정 (MANAGER+)
DELETE /api/sbom/software/:id             # SW 삭제 — 맵핑된 자산은 자동 해제 (MANAGER+)
POST   /api/sbom/software/:id/components  # 라이브러리 추가 (MANAGER+)
PATCH  /api/sbom/components/:id           # 라이브러리 수정 (MANAGER+)
DELETE /api/sbom/components/:id           # 라이브러리 삭제 (MANAGER+)
GET    /api/sbom/software/:id/cyclonedx   # CycloneDX 1.5 JSON 내보내기
POST   /api/sbom/import/cyclonedx         # CycloneDX JSON 가져오기 (MANAGER+)

# 공격 탐지 (MANAGER+, 설정 변경·이벤트 삭제는 ADMIN)
GET    /api/detection/summary             # 개요(24시간·7일 집계, 상위 IP)
GET    /api/detection/events              # 이벤트 목록 (category·severity·status·ip·days 필터, 페이지네이션)
GET    /api/detection/events/:id
PATCH  /api/detection/events/:id/status   # 상태 변경 {status, note}
POST   /api/detection/events/:id/escalate # 침해사고로 전환
DELETE /api/detection/events/:id          # 삭제 (ADMIN)
POST   /api/detection/events/test         # 알림 테스트 이벤트
GET    /api/detection/live                # 실시간 의심 IP(행위 점수)
GET    /api/detection/blocks              # 차단 IP 이력
POST   /api/detection/blocks              # 수동 차단 {ip, minutes(0=무기한), reason}
DELETE /api/detection/blocks/:id          # 차단 해제
DELETE /api/detection/login-blocks/:ip    # IP 로그인 일시 차단 해제
GET    /api/detection/settings            # 설정
PUT    /api/detection/settings            # 설정 저장 (ADMIN)
POST   /api/detection/settings/honey-token # 허니토큰 재발급 (ADMIN)

# 보안이벤트 관리
GET    /api/security-integrations         # 연동 솔루션 목록
POST   /api/security-integrations         # 연동 추가 (MANAGER+)
GET    /api/security-integrations/:id
PATCH  /api/security-integrations/:id     # 연동 수정 (MANAGER+)
DELETE /api/security-integrations/:id     # 연동 삭제 (MANAGER+)
GET    /api/security-integrations/:id/events   # 이벤트 목록 (페이지네이션)
POST   /api/security-integrations/:id/events   # 이벤트 수동 등록 (MANAGER+)
DELETE /api/security-integrations/events/:id   # 이벤트 삭제 (MANAGER+)

# IT 및 정보보호 교육
GET    /api/training/courses
POST   /api/training/courses              # (MANAGER+)
GET    /api/training/courses/:id
POST   /api/training/courses/:id/submit
DELETE /api/training/courses/:id          # (ADMIN)

# 문제은행 (MANAGER+)
GET    /api/quiz-bank                     # 목록 (category, difficulty, keyword, 페이징)
GET    /api/quiz-bank/categories          # 분류 목록
GET    /api/quiz-bank/categories/stats    # 분류별 문항 수
POST   /api/quiz-bank
PATCH  /api/quiz-bank/:id
DELETE /api/quiz-bank/:id
DELETE /api/quiz-bank/by-category         # 분류 단위 일괄 삭제
GET    /api/quiz-bank/bulk/template       # 엑셀 템플릿
POST   /api/quiz-bank/bulk                # 엑셀 일괄 등록 (동일 문제 자동 제외)

# 위협 관리
GET    /api/threats                       # 위협 목록
GET    /api/threats/:id
POST   /api/threats                       # (MANAGER+)
PATCH  /api/threats/:id                   # (MANAGER+)
DELETE /api/threats/:id                   # (MANAGER+)
GET    /api/threats/defaults              # 기본 위협항목 마스터 목록 (140개)
GET    /api/threats/defaults/check        # 기본항목 로드 가능 여부·중복 확인
POST   /api/threats/defaults              # 기본 위협항목 일괄 로드
POST   /api/threats/defaults/item         # 기본항목 추가 (ADMIN)
PATCH  /api/threats/defaults/:id          # 기본항목 수정 (ADMIN)
DELETE /api/threats/defaults/:id          # 기본항목 삭제 (ADMIN)
POST   /api/threats/defaults/bulk-delete  # 기본항목 선택 일괄 삭제 (ADMIN, {ids:[...]})
POST   /api/threats/reset                 # 위협 카탈로그 초기화 (MANAGER+)

# 위험평가 · 위험처리 계획
GET    /api/risk/years                    # 평가 연도 목록
GET    /api/risk/rounds                   # 차수 목록 (?year=YYYY)
POST   /api/risk/rounds                   # 차수 생성 (MANAGER+)
PATCH  /api/risk/rounds/:id               # 차수 수정 (MANAGER+)
DELETE /api/risk/rounds/:id               # 차수 삭제 (MANAGER+)
GET    /api/risk/rounds/:roundId/assessments        # 평가 항목 목록 (검색·페이징)
GET    /api/risk/rounds/:roundId/export/excel       # 엑셀 다운로드 (요약 + 자산별 시트)
POST   /api/risk/rounds/:roundId/auto-populate      # 자산×위협 전수 자동생성 (MANAGER+)
POST   /api/risk/assessments                        # 평가 항목 추가 (MANAGER+)
PATCH  /api/risk/assessments/:id                    # 평가 항목 수정 (MANAGER+)
DELETE /api/risk/assessments/:id                    # 평가 항목 삭제 (MANAGER+)
PATCH  /api/risk/assessments/bulk-treatment         # 처리방법 일괄처리 (MANAGER+)
GET    /api/risk/rounds/:roundId/treatment-plans    # 위험처리 계획 목록
PATCH  /api/risk/assessments/:id/treatment-plan     # 처리 계획 수정 (MANAGER+)

# 운영현황관리 (v1.19.0+)
GET    /api/operation-status/years        # 등록된 연도 목록
GET    /api/operation-status              # 항목 목록 (?year=&type=ISMS|PRIVACY)
GET    /api/operation-status/summary      # 연도 이행 집계 (?year=, 유형별·월별)
POST   /api/operation-status              # 항목 등록 (MANAGER+)
PATCH  /api/operation-status/:id          # 항목 수정 (MANAGER+)
PATCH  /api/operation-status/:id/month    # 월 칸 계획/이행 토글 (MANAGER+)
DELETE /api/operation-status/:id          # 항목 삭제 (MANAGER+)
POST   /api/operation-status/defaults     # 기본 항목 불러오기 (?year=&type=, MANAGER+)
GET    /api/operation-status/default-items      # 기본항목 마스터 목록 (?type=&activeOnly=, MANAGER+)
POST   /api/operation-status/default-items      # 기본항목 등록 (ADMIN)
PATCH  /api/operation-status/default-items/:id  # 기본항목 수정 (ADMIN)
DELETE /api/operation-status/default-items/:id  # 기본항목 삭제 (ADMIN)
POST   /api/operation-status/copy         # 연도 구성 복사 (?fromYear=&toYear=&type=, MANAGER+)
DELETE /api/operation-status              # 연도·구분 전체 삭제 (?year=&type=, MANAGER+)

# 보안성 심의 (v1.17.0+)
GET    /api/security-reviews              # 목록 (status, reviewType, keyword 필터)
GET    /api/security-reviews/summary      # 상태별 현황 카드 집계
GET    /api/security-reviews/:id          # 상세 (체크리스트 항목 포함)
POST   /api/security-reviews              # 심의 요청 (multipart, 설계서 첨부 — 로그인 사용자)
PATCH  /api/security-reviews/:id          # 요청 수정 (MANAGER+)
POST   /api/security-reviews/:id/decision # 심의 결과 등록 (승인/조건부/반려, MANAGER+)
DELETE /api/security-reviews/:id          # 삭제 (MANAGER+)
POST   /api/security-reviews/:id/file     # 첨부파일 등록 (multipart)
GET    /api/security-reviews/:id/file     # 첨부파일 다운로드
POST   /api/security-reviews/:id/items    # 검토 항목 추가 (MANAGER+)
PATCH  /api/security-reviews/items/:itemId  # 항목 판정·의견 (MANAGER+)
DELETE /api/security-reviews/items/:itemId  # 항목 삭제 (MANAGER+)
GET    /api/reports/security-reviews/:id/pdf # 심의 결과 보고서 PDF (심의 완료 건)

# 소스 취약점 점검 (SAST, MANAGER+)
GET    /api/source-scan/repos             # GitHub 저장소 목록
POST   /api/source-scan/run               # 점검 실행 (의존성·코드·시크릿·SAST)
GET    /api/source-scan/scans             # 점검 이력
GET    /api/source-scan/scans/:id         # 점검 상세 (발견 목록)
DELETE /api/source-scan/scans/:id         # 점검 이력 삭제
DELETE /api/source-scan/scans?ids=1,2,3   # 점검 이력 일괄 삭제 (MANAGER+)
GET    /api/admin/github-config           # GitHub PAT 설정 조회 (ADMIN, 마스킹)
PUT    /api/admin/github-config           # 설정 저장 (ADMIN)
POST   /api/admin/github-config/test      # 연결 테스트 (ADMIN)

# 백업 관리 (ADMIN)
POST   /api/admin/backup/download         # 즉시 백업 후 암호화 파일 다운로드
POST   /api/admin/backup/save             # 서버 저장 방식 백업
POST   /api/admin/backup/restore          # 암호화 백업 복원 (비밀번호 검증)
GET    /api/admin/backup/files            # 저장된 백업 파일 목록
POST   /api/admin/backup/files/:filename/download  # 비밀번호 검증 후 다운로드 (decrypt=true 면 복호화 JSON)
DELETE /api/admin/backup/files/:filename
GET    /api/admin/backup/history          # 백업 이력
GET    /api/admin/backup/config           # 정기 백업 Cron 설정 조회
PUT    /api/admin/backup/config           # 정기 백업 설정 저장

# 공지사항
GET    /api/notices                       # 활성 공지 목록
GET    /api/notices/all                   # 전체 공지 (ADMIN)
POST   /api/notices                       # (ADMIN)
PUT    /api/notices/:id                   # (ADMIN)
DELETE /api/notices/:id                   # (ADMIN)

# 수신함
GET    /api/inbox                         # 메시지 목록
GET    /api/inbox/unread-count            # 미읽음 건수
PATCH  /api/inbox/:id/read
PATCH  /api/inbox/read-all
DELETE /api/inbox                         # 수신함 비우기
POST   /api/inbox/:id/approve             # 승인 액션 처리
POST   /api/inbox/:id/reject

# 외부 연동 프록시
GET    /api/rss/krcert                    # KRCERT RSS (?days=, 취약점정보·보안공지)
GET    /api/nvd/cve/:cveId                # NVD CVE 조회 (CVSS·심각도·설명)
GET    /api/law-proxy/search              # 법제처 Open API 법령·행정규칙 검색
GET    /api/law-proxy/content             # 법령 본문(조문) 조회

# 보안 지표 (KPI)
GET    /api/metrics/summary

# 리포트 (MANAGER+)  ?lang=ko|en 파라미터로 한/영 파일명·헤더 자동 전환
GET    /api/reports/vulnerabilities/pdf
GET    /api/reports/training/pdf
GET    /api/reports/policies/pdf
GET    /api/reports/assets/pdf
GET    /api/reports/incidents/pdf
GET    /api/reports/isms/pdf              # ?year=YYYY 필요
GET    /api/reports/privacy/pdf           # 개인정보 현황보고서 (화면과 동일한 그래프 구성)
GET    /api/reports/source-scan/:scanId/pdf  # SAST 점검 보고서 (가로 A4)
GET    /api/reports/security-reviews/:id/pdf # 보안성 심의 결과 보고서 (심의 완료 건, 로그인 사용자)
GET    /api/reports/policies/csv
GET    /api/reports/vulnerabilities/csv
GET    /api/reports/assets/csv
GET    /api/reports/incidents/csv
GET    /api/reports/users/pdf             # (ADMIN)
GET    /api/reports/users/csv             # (ADMIN)

# 월간 보안점검
GET    /api/monthly-checks               # 목록 (?yearMonth=YYYY-MM)
GET    /api/monthly-checks/summary       # 완료 현황 (?yearMonth=YYYY-MM)
GET    /api/monthly-checks/months        # 기록이 있는 년월 목록
POST   /api/monthly-checks               # 항목 등록
POST   /api/monthly-checks/defaults      # 기본 32개 항목 일괄 등록 (?yearMonth=YYYY-MM)
GET    /api/monthly-checks/previous-month # 점검 내역이 있는 가장 최근 이전 월 (v1.8.0+)
POST   /api/monthly-checks/copy-previous  # 이전 월 항목 구성 복사 (v1.8.0+, ?yearMonth=YYYY-MM)
PATCH  /api/monthly-checks/:id           # 항목 수정
DELETE /api/monthly-checks/:id           # 항목 삭제

# 일괄 등록 (MANAGER+)
GET    /api/assets/bulk/template
POST   /api/assets/bulk
GET    /api/sbom/bulk/template
POST   /api/sbom/bulk
GET    /api/policies/bulk/template
POST   /api/policies/bulk
GET    /api/vulnerabilities/bulk/template
POST   /api/vulnerabilities/bulk
GET    /api/incidents/bulk/template
POST   /api/incidents/bulk

# 사용자 일괄 등록 (ADMIN)
GET    /api/admin/users/bulk/template
POST   /api/admin/users/bulk

# ISMS-P 증적관리
GET    /api/isms/items                    # 항목 목록 (year, domainCode 필터)
GET    /api/isms/items/:id
GET    /api/isms/items/:id/note           # 항목별 의견·현재 상태 (항목+연도 1건, v1.13.0+)
PUT    /api/isms/items/:id/note
PATCH  /api/isms/items/:id/guide          # 이행 가이드 (연도 무관, v1.13.0+)
PATCH  /api/isms/items/:id/defaults       # 기본 증적제목·증적내용 (v1.16.0+, ADMIN)
POST   /api/isms/items/:itemId/policies/:policyId    # 통제항목 × 정책(장 전체) 매핑 추가
DELETE /api/isms/items/:itemId/policies/:policyId    # 장 전체 매핑 해제
POST   /api/isms/items/:itemId/articles/:articleId   # 통제항목 × 조(條) 매핑 추가
DELETE /api/isms/items/:itemId/articles/:articleId   # 조 매핑 해제
GET    /api/isms/items/:id/evidences      # 증적 목록 (year 필터)
POST   /api/isms/items/:id/evidences
PATCH  /api/isms/evidences/:id
DELETE /api/isms/evidences/:id
GET    /api/isms/evidences/search         # 다른 항목 증적 검색 (참조 등록용)
POST   /api/isms/items/:id/evidence-refs  # 다른 항목 증적 파일 참조 등록
GET    /api/isms/evidences/:id/file       # 증적 파일 다운로드
DELETE /api/isms/evidences/:id/file
GET    /api/isms/copy-previous/status     # 전년도 증적 가져오기 가능 여부 (v1.16.0+)
POST   /api/isms/copy-previous            # 전년도 증적 가져오기 (v1.16.0+)
DELETE /api/isms/copy-previous            # 가져오기 초기화 (가져온 레코드만 삭제, v1.16.0+)
GET    /api/isms/items/:id/previous-evidences  # 항목별 전년도 가져오기 후보 (v1.44.0+)
POST   /api/isms/items/:id/copy-previous       # 항목별 전년도 증적 가져오기 (v1.44.0+)
GET    /api/isms/summary
GET    /api/isms/export/csv
GET    /api/isms/import/template
POST   /api/isms/import
GET    /api/isms/mappings/export          # 등록된 통제항목-정책 매핑 엑셀 다운로드
GET    /api/isms/mappings/template        # 매핑 일괄 업로드 템플릿
POST   /api/isms/mappings/import          # 매핑 일괄 업로드 (replace=true 면 기존 매핑 대체)

# ISMS 결함관리
GET    /api/isms-defects                  # 연도별 결함 목록 (year·심사구분·결함구분·중요도·상태·검색어)
GET    /api/isms-defects/years            # 결함·보고서가 있는 연도 목록
GET    /api/isms-defects/summary          # 연도 요약 (상태별 건수·기한초과·조치율·보고서 작성 여부)
GET    /api/isms-defects/:id
POST   /api/isms-defects                  # 결함 등록 (multipart: data + file)
PATCH  /api/isms-defects/:id
DELETE /api/isms-defects/:id
GET    /api/isms-defects/:id/file         # 결함 첨부파일 다운로드
GET    /api/isms-defects/report           # 연도별 결함 조치 보고서 (없으면 exists=false)
PUT    /api/isms-defects/report           # 보고서 저장 (연도당 1건 upsert, multipart)
DELETE /api/isms-defects/report
GET    /api/isms-defects/report/file      # 보고서 첨부파일 다운로드
GET    /api/isms-defects/export/csv       # 연도별 결함 CSV

# 코드 관리
GET    /api/codes/:groupCode              # 코드값 목록 (인증 불필요 — 회원가입 부서 드롭다운)
GET    /api/admin/codes                   # 코드 그룹 목록 (ADMIN)
POST   /api/admin/codes                   # 코드 그룹 생성 (ADMIN)
PATCH  /api/admin/codes/:groupCode        # 코드 그룹 수정 (ADMIN)
DELETE /api/admin/codes/:groupCode        # 코드 그룹 삭제 (ADMIN)
GET    /api/admin/codes/:groupCode/values
POST   /api/admin/codes/:groupCode/values
PATCH  /api/admin/codes/:groupCode/values/:id
DELETE /api/admin/codes/:groupCode/values/:id

# 보안용어집 (v1.21.0+)
GET    /api/glossary                        # 용어 목록 (?keyword=&category=&activeOnly=)
GET    /api/glossary/summary                # 총 건수·분류별 건수·약어 수
POST   /api/glossary                        # 용어 등록 (ADMIN)
PATCH  /api/glossary/:id                    # 용어 수정 (ADMIN)
DELETE /api/glossary/:id                    # 용어 삭제 (ADMIN)
GET    /api/glossary/bulk/template          # 엑셀 템플릿 (ADMIN)
POST   /api/glossary/bulk                   # 엑셀 일괄 등록 (?overwrite=, ADMIN)

# 관련 사이트 (v1.23.0+)
GET    /api/related-sites                   # 사이트 목록 + 가져온 게시물 (?keyword=&category=&activeOnly=)
GET    /api/related-sites/:id               # 사이트 1건
POST   /api/related-sites                   # 사이트 등록 (MANAGER+)
PATCH  /api/related-sites/:id               # 사이트 수정 (MANAGER+)
DELETE /api/related-sites/:id               # 사이트 삭제 (MANAGER+)
POST   /api/related-sites/:id/refresh       # 사이트 1건 내용 새로고침 (MANAGER+)
POST   /api/related-sites/refresh           # 전체 새로고침 (MANAGER+)

# 보안문서
GET    /api/sec-docs                        # 목록 (category, keyword, page, size)
GET    /api/sec-docs/:id                    # 상세
GET    /api/sec-docs/:id/versions           # 버전 이력
POST   /api/sec-docs                        # 등록 (MANAGER+, multipart)
POST   /api/sec-docs/:id/versions           # 새 버전 추가 (MANAGER+, multipart)
PATCH  /api/sec-docs/:id                    # 메타 수정 (MANAGER+)
DELETE /api/sec-docs/:id                    # 전체 버전 삭제 (MANAGER+)
DELETE /api/sec-docs/:id/version            # 단일 버전 삭제 (MANAGER+)
GET    /api/sec-docs/:id/download           # 파일 다운로드
GET    /api/sec-docs/:id/preview            # PPT·워드 미리보기 (서버에서 PDF 변환, 결과 캐시)

# RBAC 권한관리 (ADMIN)
GET    /api/auth/my-permissions             # 현재 사용자 유효 권한
GET    /api/admin/roles                       # 커스텀 Role 목록 (기본 역할 행 제외)
POST   /api/admin/roles
PUT    /api/admin/roles/:id
DELETE /api/admin/roles/:id
GET    /api/admin/roles/builtin             # 기본 역할 3종 현재 권한·계정 수 (v1.18.0+)
PUT    /api/admin/roles/builtin/:role       # MANAGER·USER 권한 저장 (v1.18.0+)
GET    /api/admin/roles/:id/users           # Role 배정 사용자 목록
POST   /api/admin/roles/:id/users/:userId   # 사용자 배정
DELETE /api/admin/roles/:id/users/:userId   # 사용자 제거

# 관리자 (ADMIN)
GET    /api/admin/users
POST   /api/admin/users
PATCH  /api/admin/users/:id
DELETE /api/admin/users/:id
POST   /api/admin/users/:id/unlock        # 비밀번호 오류 횟수 초기화·잠금 해제 (ADMIN)
GET    /api/admin/audit-logs              # ?dateFrom=&dateTo= (ISO 8601)
GET    /api/admin/error-logs              # 에러 로그 조회 (level·source·status·keyword·기간, ADMIN)
GET    /api/admin/error-logs/stats        # 상태별·기간별 요약과 반복 오류 Top 5
GET    /api/admin/error-logs/:id          # 오류 상세 (스택트레이스·User-Agent 포함)
PATCH  /api/admin/error-logs/:id          # 처리 상태·메모 저장
DELETE /api/admin/error-logs/:id          # 오류 로그 1건 삭제
DELETE /api/admin/error-logs              # 오래된 로그 정리 (?days= , 0이면 전체)
DELETE /api/admin/error-logs/handled      # 처리완료·무시 로그 정리
GET    /api/admin/error-logs/export       # 조회 조건대로 엑셀 내려받기
POST   /api/error-logs/client             # 화면(JS) 오류 보고 (로그인 사용자)
GET    /api/admin/performance/logs        # 성능관리 — 지연 기록 조회 (logType·keyword·minMs·기간, ADMIN)
GET    /api/admin/performance/stats       # 성능관리 요약 통계
GET    /api/admin/performance/config      # 지연 기준·보관기간 조회
PUT    /api/admin/performance/config      # 지연 기준·보관기간 저장
DELETE /api/admin/performance/logs        # 기록 삭제 (?days= 미지정 시 전체)
GET    /api/admin/users/simple            # 활성 사용자 목록 (담당자 선택용, MANAGER+)
GET    /api/admin/notification-config     # 알림 방식·Slack 연동 설정 (토큰은 마스킹)
PUT    /api/admin/notification-config
POST   /api/admin/notification-config/slack/test   # Slack 연동 테스트 (ADMIN)
GET    /api/admin/security-config         # 로그인 실패 잠금 정책 조회
PUT    /api/admin/security-config         # 로그인 실패 잠금 정책 저장
POST   /api/admin/tools/encrypt           # 설정값 jasypt 암호화 도구
GET    /api/monthly-checks/default-items  # 월간점검 기본 항목 마스터 (코드관리)

# 정보보호위원회 (MANAGER+ 쓰기)
GET    /api/committee/years
GET    /api/committee?year=YYYY
GET    /api/committee/:id
POST   /api/committee
PATCH  /api/committee/:id
DELETE /api/committee/:id
POST   /api/committee/:meetingId/files            # 파일 추가 (multipart)
DELETE /api/committee/files/:fileId
GET    /api/committee/files/:fileId/download

# 내부감사 (MANAGER+ 쓰기)
GET    /api/internal-audit/years
GET    /api/internal-audit?year=YYYY
GET    /api/internal-audit/:id                    # 상세 (targets+items+files)
POST   /api/internal-audit
PATCH  /api/internal-audit/:id
DELETE /api/internal-audit/:id
POST   /api/internal-audit/:auditId/targets
PATCH  /api/internal-audit/targets/:targetId
DELETE /api/internal-audit/targets/:targetId
POST   /api/internal-audit/:auditId/items
PATCH  /api/internal-audit/items/:itemId
DELETE /api/internal-audit/items/:itemId
POST   /api/internal-audit/:auditId/files         # 파일 추가 (multipart)
DELETE /api/internal-audit/files/:fileId
GET    /api/internal-audit/files/:fileId/download

# 보안 결함사항 (MANAGER+ 쓰기)
GET    /api/security-findings/years
GET    /api/security-findings                     # ?year, ?status, ?riskLevel, ?auditType, ?sourceType, ?keyword, ?page, ?size
                                                  #   sourceType=ISMS_DEFECT(ISMS 결함관리 연동) | MANUAL(직접 등록)
GET    /api/security-findings/:id
POST   /api/security-findings                     # (MANAGER+, multipart)
PATCH  /api/security-findings/:id                 # (MANAGER+, multipart)
DELETE /api/security-findings/:id
GET    /api/security-findings/:id/download
# ISMS 결함관리에서 가져온 건(sourceType=ISMS_DEFECT)은 PATCH·DELETE 가 거부된다 — 원본을 고칠 것

# Okta SSO (v1.54.0+)
GET    /api/auth/okta/config               # Okta 설정 조회 (인증 불필요, enabled 시 반환)
POST   /api/auth/okta/token               # Okta PKCE 코드 교환 → JWT 발급
GET    /api/admin/okta/test               # Okta 연결 테스트 (ADMIN)

# 수탁사 관리 (MANAGER+ 쓰기)
GET    /api/privacy/contractors                          # 수탁사 목록
POST   /api/privacy/contractors                          # 수탁사 등록
PATCH  /api/privacy/contractors/:id                      # 수탁사 수정
DELETE /api/privacy/contractors/:id                      # 수탁사 삭제
POST   /api/privacy/contractors/parse-policy             # 개인정보처리방침 URL 파싱 (v1.8.0+, 미리보기)
POST   /api/privacy/contractors/bulk                     # 수탁사 일괄 등록 (v1.8.0+, 중복 자동 제외)

# 피싱 모의훈련
GET    /api/phishing/send-logs                           # 발송 처리 결과 로그 (v1.8.0+)

# 비상연락망
GET    /api/emergency-contacts/groups                    # 연락 그룹 목록 (연락처 포함, 연락 순서대로)
POST   /api/emergency-contacts/groups                    # 연락 그룹 등록 (MANAGER+)
PATCH  /api/emergency-contacts/groups/:id                # 그룹 수정 (MANAGER+)
PATCH  /api/emergency-contacts/groups/:id/toggle         # 활성/비활성 전환
DELETE /api/emergency-contacts/groups/:id                # 그룹 삭제 (ADMIN, 연락처 남아 있으면 거부)
POST   /api/emergency-contacts/contacts                  # 연락처 등록 (MANAGER+)
PATCH  /api/emergency-contacts/contacts/:id              # 연락처 수정 (MANAGER+, 그룹 이동 가능)
PATCH  /api/emergency-contacts/contacts/:id/toggle       # 활성/비활성 전환
DELETE /api/emergency-contacts/contacts/:id              # 연락처 삭제 (MANAGER+)

# 재해복구·BCP 훈련
GET    /api/bcp/scenarios                                # 훈련 시나리오 목록 (대응 단계 포함)
POST   /api/bcp/scenarios                                # 시나리오 등록 (MANAGER+)
PATCH  /api/bcp/scenarios/:id                            # 시나리오 수정 (단계 전량 교체)
PATCH  /api/bcp/scenarios/:id/toggle                     # 활성/비활성 전환
DELETE /api/bcp/scenarios/:id                            # 시나리오 삭제 (ADMIN, 실시 이력 있으면 거부)
GET    /api/bcp/exercises                                # 훈련 목록 (단계 집계·달성률·판정)
GET    /api/bcp/exercises/:id                            # 훈련 상세 + 단계별 수행 결과
POST   /api/bcp/exercises                                # 훈련 등록 (시나리오 단계 복사)
POST   /api/bcp/exercises/:id/start                      # 훈련 시작
PATCH  /api/bcp/exercises/:id/steps/:stepId              # 단계 수행 결과 기록 (성공/부분/실패)
POST   /api/bcp/exercises/:id/complete                   # 완료 처리 (달성률·판정 자동 산출)
POST   /api/bcp/exercises/:id/cancel                     # 훈련 취소
DELETE /api/bcp/exercises/:id                            # 훈련 삭제 (ADMIN)

# 메일서버(SMTP) 설정 (ADMIN, v1.8.0+)
GET    /api/admin/mail-config                            # 설정 조회 (비밀번호 마스킹)
PUT    /api/admin/mail-config                            # 설정 저장
POST   /api/admin/mail-config/test                       # 연결 테스트

# 수탁사 점검항목 관리 (MANAGER+, v1.52.0+)
GET    /api/privacy/contractor-check-items               # 점검항목 목록
POST   /api/privacy/contractor-check-items               # 점검항목 생성
PATCH  /api/privacy/contractor-check-items/:id           # 점검항목 수정
DELETE /api/privacy/contractor-check-items/:id           # 점검항목 삭제
POST   /api/privacy/contractor-check-items/sync-defaults # 기본항목에서 동기화

# 수탁사 점검 (MANAGER+, v1.52.0+)
GET    /api/privacy/contractors/:contractorId/checks               # 점검 목록 (?year=YYYY)
POST   /api/privacy/contractors/:contractorId/checks               # 점검 생성
GET    /api/privacy/contractors/:contractorId/checks/:checkId      # 점검 상세 (항목+결과)
PATCH  /api/privacy/contractor-checks/:checkId                     # 점검 수정
DELETE /api/privacy/contractor-checks/:checkId                     # 점검 삭제
GET    /api/privacy/contractor-checks/:checkId/results             # 항목별 결과 목록
PUT    /api/privacy/contractor-checks/:checkId/results/:itemId     # 결과 업데이트

# 개인정보보호 — 공통 CRUD 규약 (조회 인증 필요, 쓰기 MANAGER+)
#   GET /  ·  GET /:id  ·  POST /  ·  PATCH /:id  ·  DELETE /:id
/api/privacy/processing            # 개인정보 처리현황
/api/privacy/files                 # 개인정보 파일관리
/api/privacy/consents              # 개인정보 수집·이용 관리
/api/privacy/provisions            # 개인정보 제공관리 (제3자·공동이용·국외이전)
/api/privacy/retentions            # 개인정보 보유기간 관리
/api/privacy/disposals             # 개인정보 파기관리
/api/privacy/dpia                  # 개인정보 영향평가(DPIA)
/api/privacy/breaches              # 개인정보 유출관리
/api/privacy/rights-requests       # 정보주체 권리행사 관리
/api/privacy/safeguards            # 개인정보 보호조치 관리

# 개인정보보호 — 개별 엔드포인트
POST   /api/privacy/consents/:id/versions   # 동의서 개정본 생성 (복사 → DRAFT)
GET    /api/privacy/retentions/expiring     # 만료예정 목록 (?days=30)
GET    /api/privacy/report                  # 개인정보 현황보고서 (9개 영역 집계)

# 개인정보보호 — 보고서
GET    /api/reports/privacy/pdf     # 개인정보 현황보고서 PDF (MANAGER+, ?lang=ko|en)

# 시스템
GET    /api/system/version          # 백엔드 기술스택 버전 (인증 필요 — 환경설정 정보 탭)

# 이메일 승인 (인증 불필요 — 이메일 링크용)
GET    /api/admin/approve/:token
GET    /api/admin/reject/:token
```

---

## 디렉토리 구조

```
ksecportal/
├── docker-compose.yml
├── .env.example
├── start.sh / start.ps1             # compose 래퍼 (--build / --clean / --logs)
├── docs/                            # 매뉴얼·API·설치/배포 가이드 (user-manual.md 가 인앱 도움말 원본)
├── release/vX.Y.Z/RELEASE_NOTES.md  # 버전별 릴리즈 노트
├── scripts/
├── nginx/
│   ├── nginx.conf
│   └── error-pages/             # HTTP 에러 페이지 (400·403·404·429·500·502·503·504)
├── gotenberg/                       # 문서 변환 컨테이너 (LibreOffice + 한글 폰트, 보안문서 미리보기용)
│   ├── Dockerfile
│   └── korean-fonts.conf
├── db/
│   ├── init/                        # 최초(빈 볼륨) 기동 시에만 실행되는 fresh-install 스키마
│   │   ├── 01_schema.sql            # 전체 테이블 DDL
│   │   ├── 02_seed.sql              # 기본 관리자 + 샘플 데이터
│   │   ├── 03_comments.sql
│   │   ├── 04_assets.sql
│   │   ├── 05_incidents.sql
│   │   ├── 06_isms.sql              # ISMS-P 항목 마스터 (101개)
│   │   ├── 07_extended_schema.sql   # 추가 테이블 27개
│   │   ├── 08_extended_seed.sql     # 앱 설정 기본값 (로그인 로고, 세션 타임아웃)
│   │   ├── 09_threat_seed.sql       # 위협 카탈로그 기본 140개
│   │   ├── 10_sbom.sql              # SBOM 테이블 (CycloneDX 필드)
│   │   └── 11_source_scan.sql       # SAST 점검 이력·발견 테이블
│   └── migration/                   # 운영 DB용 수동 마이그레이션 (제약·ENUM 변경, 데이터 백필)
├── backend/
│   ├── build.gradle
│   └── src/main/java/com/monosun/secportal/
│       ├── SecPortalApplication.java
│       ├── auth/                    # JWT 인증, 사용자 엔티티, 로그인 잠금 정책
│       ├── policy/                  # 보안 정책 관리
│       ├── vulnerability/           # 취약점 관리 + 댓글
│       ├── training/                # 교육 코스 + 퀴즈 + 문제은행
│       ├── phishing/                # 모의 악성메일 훈련 (템플릿·대상·캠페인)
│       ├── bcp/                     # 재해복구·BCP 훈련 (시나리오·훈련 실시·단계 평가)
│       ├── incident/                # 보안 인시던트
│       ├── asset/                   # IT 자산 관리 + 시점(스냅샷) 이력
│       ├── sbom/                    # SBOM 관리 (SW·라이브러리 구성)
│       ├── threat/                  # 위협 카탈로그 + 기본항목 마스터
│       ├── risk/                    # 위험평가 차수·항목·위험처리 계획
│       ├── security/                # 보안이벤트 관리 (연동·이벤트)
│       ├── sourcescan/              # 소스 취약점 점검(SAST) + GitHub 연동
│       ├── secreview/               # 보안성 심의 (요청·체크리스트·결과)
│       ├── opstatus/               # 운영현황관리 (연도별 연간 운영 점검표)
│       ├── emergency/              # 비상연락망 (연락 그룹·연락처, 휴대전화·이메일 암호화)
│       ├── admin/                   # 사용자 관리 (ADMIN), 설정 암호화 도구
│       ├── audit/                   # 감사 로그
│       ├── errorlog/                # 에러 로그 관리
│       ├── isms/                    # ISMS-P 증적관리 (의견·가이드·전년도 가져오기)
│       ├── ismsdefect/              # ISMS 결함관리 (연도별 결함 + 조치 보고서, 보안 결함사항 자동 반영)
│       ├── monthlycheck/            # 월간 보안점검 + 기본항목 마스터
│       ├── privacy/                 # 개인정보보호 14개 도메인 (수탁사·처리현황·DPIA·유출 등)
│       ├── legal/                   # 법제처 Open API 프록시 (법령·행정규칙)
│       ├── secdoc/                  # 보안문서 관리 (버전 이력)
│       ├── glossary/                # 보안 용어집
│       ├── relatedsite/             # 관련 사이트 (피드·소개문 수집, 일 1회 스케줄러)
│       ├── rbac/                    # RBAC 권한관리
│       ├── committee/               # 정보보호위원회 (회의·파일)
│       ├── internalaudit/           # 내부감사 (대상·항목·파일)
│       ├── secfinding/              # 보안 결함사항 (ISMS 결함 연동분 + 직접 등록분)
│       ├── code/                    # 공통 코드 관리
│       ├── setting/                 # 앱 전역 설정 (app_settings)
│       ├── backup/                  # DB 암호화 백업·복원·스케줄
│       ├── notice/                  # 공지사항
│       ├── inbox/                   # 수신함 (승인 워크플로 메시지)
│       ├── rss/                     # KRCERT RSS 수집
│       ├── nvd/                     # NVD CVE 조회
│       ├── metrics/                 # KPI 집계 API
│       ├── notification/            # 이메일·Slack 알림 + 스케줄러, SMTP 설정
│       ├── report/                  # PDF/CSV 리포트
│       └── common/                  # 공통 (응답 형식, 예외, 보안 설정, 버전 API)
└── frontend/
    └── src/
        ├── main.js
        ├── api/index.js             # Axios 클라이언트 + 모든 API 함수
        ├── stores/
        │   ├── auth.js              # Pinia 인증 스토어
        │   └── uiSettings.js        # UI 설정 스토어 (테마·폰트·로고)
        ├── router/index.js
        ├── config/navMenu.js        # 좌측 네비게이션 정의 (AppLayout·메뉴순서 설정 공용 원본)
        ├── i18n/
        │   ├── ko.json
        │   └── en.json
        ├── components/layout/
        │   ├── AppLayout.vue        # 사이드바 + 네비게이션
        │   └── icons.js
        └── views/
            ├── auth/                # 로그인, 회원가입
            ├── dashboard/           # 대시보드 현황 5종 (위험·취약점·인시던트·이행률·증적)
            ├── policy/              # 정책 목록·상세·폼 (마크다운 편집기)
            ├── vulnerability/       # 취약점 목록·상세(댓글)·폼
            ├── threat/              # 위협 관리 (카탈로그 CRUD)
            ├── risk/                # 위험평가, 위험처리 계획
            ├── incident/            # 인시던트 목록·상세·폼
            ├── asset/               # 자산 목록·상세·폼
            ├── sbom/                # SBOM 관리 (SW·라이브러리·엑셀 일괄등록)
            ├── security/            # 보안이벤트 관리
            ├── sourcescan/          # 소스 취약점 점검 (SAST)
            ├── secreview/           # 보안성 심의
            ├── opstatus/            # 운영현황관리
            ├── emergency/           # 비상연락망
            ├── log/                 # 로그 통합관리 (개인정보·AD·NAC·망연계·통합검색)
            ├── training/            # 교육 목록·상세(퀴즈)·교육훈련 결과
            ├── phishing/            # 모의 악성메일 훈련
            ├── bcp/                 # 재해복구·BCP 훈련
            ├── isms/                # ISMS-P 증적관리, ISMS 결함관리, 통제항목 매핑
            ├── monthlycheck/        # 월간 보안점검
            ├── privacy/             # 개인정보보호 14개 메뉴 + 법령준수관리·현황보고서
            ├── secdoc/              # 보안문서 관리
            ├── glossary/            # 보안용어집
            ├── cases/               # 알기쉬운 보안사례집 (docs/ 마크다운을 읽어 표시)
            ├── relatedsite/         # 관련 사이트
            ├── committee/           # 정보보호위원회
            ├── internalaudit/       # 내부감사
            ├── secfinding/          # 보안 결함사항
            ├── inbox/               # 수신함
            ├── help/                # 도움말 (웹 매뉴얼 뷰어)
            ├── settings/            # UI 환경설정 (반응형 2열 그리드)
            └── admin/               # 사용자·코드·감사 로그·RBAC·백업·공지·메뉴순서 관리
```

---

## 데이터베이스 테이블

| 테이블 | 설명 |
|--------|------|
| `users` | 사용자 (ADMIN / MANAGER / USER) |
| `policies` | 보안 정책 (지침 &gt; 장 단위) |
| `policy_mgmt_docs` | 보안정책관리 정책 문서 (규정·지침·가이드·절차서·매뉴얼, 문서번호·주관부서·시행/폐지) |
| `policy_mgmt_revisions` | 정책 문서 버전(제정·개정·폐지) — 제·개정일·시행일·승인자·개정 사유·주요 개정사항·파일 |
| `policy_articles` | 정책 본문을 세분화한 조(條) |
| `policy_acknowledgments` | 정책 수신 확인 기록 |
| `vulnerabilities` | 취약점 |
| `vulnerability_comments` | 취약점 댓글 |
| `training_courses` | 교육 코스 |
| `quiz_questions` | 퀴즈 문항 (코스에 출제된 문항) |
| `quiz_bank_questions` | 문제은행 (분류·난이도·해설, 랜덤 출제 원본) |
| `training_completions` | 교육 이수 기록 |
| `phishing_templates` | 모의 악성메일 템플릿 (HTML 본문·변수 치환) |
| `phishing_targets` | 모의훈련 발송대상 |
| `phishing_campaigns` | 모의훈련 캠페인 (생성·실시·완료·취소) |
| `phishing_campaign_targets` | 캠페인별 대상 발송·열람·클릭·신고 추적 및 발송 결과 로그 |
| `emergency_contact_groups` | 비상연락망 연락 그룹 (내부 조직·외부 기관·협력사 구분, 표시 순서) |
| `emergency_contacts` | 비상연락망 연락처 (연락 순서·역할·24시간 여부, 휴대전화·이메일 AES-256-GCM 암호화) |
| `bcp_scenarios` | 재해복구·BCP 훈련 시나리오 (재해 유형·상황 설정·목표 RTO/RPO) |
| `bcp_scenario_steps` | 시나리오 대응 단계 (담당 역할·수행 절차·목표 소요시간·판정 기준) |
| `bcp_exercises` | 훈련 실시 기록 (방식·참가자·실제 RTO/RPO·달성률·판정·총평·개선사항) |
| `bcp_exercise_steps` | 훈련 단계별 수행 결과 (실시 시점 시나리오 단계 복사본) |
| `audit_logs` | 감사 로그 |
| `slow_logs` | 성능관리 — 지연 기준 초과 화면 요청·SQL 기록 |
| `error_logs` | 에러 로그 — 서버 예외·화면 JS 오류·스케줄러 실패 기록 (발생위치·등급·처리상태·스택트레이스) |
| `assets` | IT 자산 (sbom_software_id로 SBOM SW 맵핑) |
| `sbom_software` | SBOM SW 정보 (name+version UNIQUE) |
| `sbom_components` | SW별 포함 라이브러리 — CycloneDX component 필드 (type·group·name·version·purl·SPDX 라이선스) |
| `incidents` | 보안 인시던트 |
| `security_integrations` | 보안솔루션 연동 정보 |
| `security_events` | 보안 이벤트 수집 기록 |
| `detection_events` | 공격 탐지 이벤트 — 유형(허니팟·LLM 에이전트·허니토큰·미끼 계정·행위·로그인 공격)·심각도·출발지 IP·횟수·처리 상태·침해사고 연결 |
| `detection_blocked_ips` | 공격 탐지 IP 차단 이력 — 자동/수동, 만료 시각, 해제 이력 |
| `code_groups` | 공통 코드 그룹 |
| `code_values` | 공통 코드값 |
| `notification_config` | 알림 방식 설정 |
| `inbox_messages` | 받은 메시지함 |
| `notices` | 공지사항 |
| `pending_admin_actions` | 이메일 승인 대기 중인 관리자 액션 |
| `isms_items` | ISMS-P 인증 항목 마스터 (101개, 기본 증적제목·증적내용·이행가이드·예시 증적자료명·증적 유효기간 포함) |
| `isms_evidences` | 연도별 증적 기록 (`copied_from_year` — 전년도 가져오기 출처, `valid_from` — 유효기간 기준일) |
| `isms_item_notes` | 항목+연도별 의견·현재 상태 설명 (v1.13.0) |
| `isms_defects` | ISMS-P 심사 결함 — 연도별 1건씩 (결함번호·인증기준·결함내용·조치계획/내용·조치기한·상태) |
| `isms_defect_reports` | 연도별 결함 조치 보고서 (연도당 1건 — 심사개요·총평·보고서 본문·종합의견) |
| `monthly_check_items` | 월간 보안점검 항목 (년월·우선순위·점검결과) |
| `monthly_check_evidences` | 월간 보안점검 증적 (파일 첨부) |
| `sec_docs` | 보안문서 (버전 이력, document_key로 그룹화) |
| `glossary_terms` | 보안 용어집 (한글·영문·약어·분류·의미·키워드, 코드 관리에서 관리, v1.21.0) |
| `related_sites` | 관련 사이트 (이름·주소·피드 주소·분류·설명·수집 상태·소개문, v1.23.0) |
| `related_site_items` | 관련 사이트에서 가져온 최신 게시물 캐시 (제목·링크·요약·게시일, 새로고침 시 교체, v1.23.0) |
| `custom_roles` | RBAC Role — 커스텀 Role + 기본 역할 권한 행(`builtin_role` = MANAGER/USER, v1.18.0) |
| `role_permissions` | Role별 메뉴 권한 (read/write/delete) |
| `user_custom_roles` | 사용자-Role 매핑 |
| `committee_meetings` | 정보보호위원회 회의 (연도·회차·개최일·상태) |
| `committee_files` | 회의 첨부파일 (안건·회의록·기타) |
| `internal_audits` | 내부감사 (연도·기간·담당자·상태) |
| `audit_targets` | 감사 점검대상 |
| `audit_items` | 감사 점검항목 (결과: PASS/FAIL/NA, 발견사항·조치사항) |
| `audit_files` | 감사 첨부파일 (보고서 등) |
| `security_findings` | 보안 결함사항 (ISMS-P 인증기준·위험도·시정조치·처리상태). `source_type`=MANUAL/ISMS_DEFECT, `source_defect_id`=원본 `isms_defects.id`(유니크) |
| `operation_status_defaults` | 운영현황관리 기본 항목 마스터 — 코드 관리에서 관리, 연도 구성·항목 선택의 원본 (v1.20.0) |
| `operation_status_items` | 운영현황관리 항목 — 연도·구분(ISMS/PRIVACY)·점검기준·주기·산출물·책임자, 월별 계획/이행 12비트 마스크 (v1.19.0) |
| `security_reviews` | 보안성 심의 요청 (대상 시스템·심의구분·상태·결과·설계서 첨부, v1.17.0) |
| `security_review_items` | 심의 검토 체크리스트 항목 (기본 20항목 자동 생성·적합/부적합/해당없음, v1.17.0) |
| `source_scans` | 소스 취약점 점검(SAST) 실행 이력 (저장소·심각도별 집계, v1.6.0) |
| `source_scan_findings` | 점검 발견 내역 (카테고리·심각도·OWASP/CWE·파일·라인, v1.6.0) |
| `github_config` | GitHub 연동 설정 — 단일 행, PAT·API Base URL (ADMIN, v1.6.0) |
| `backup_history` | DB 암호화 백업 이력 (파일명·크기·방식·결과, v1.49.0) |
| `threats` | 위협 카탈로그 (유형·카테고리·자산분류·대상 자산유형(복수)·발생가능성·잠재영향·위험점수) |
| `threat_defaults` | 위협 기본항목 마스터 (Master Risk Register 140개, 기본 로드용 참조 테이블, name+type+category UNIQUE) |
| `monthly_check_defaults` | 월간 보안점검 기본 항목 마스터 |
| `risk_assessment_rounds` | 위험평가 차수 (연도·차수번호·평가일·제목·상태) |
| `risk_assessments` | 위험평가 항목 (자산·위협 스냅샷, 발생가능성·영향도·등급·처리방안, 처리계획 필드 plan/plan_assignee/plan_due_date/plan_progress/plan_status) |
| `asset_snapshots` / `asset_snapshot_items` | 자산 시점(스냅샷) 이력 헤더·항목 (저장 시점 자산 목록 보관, v1.7.0) |
| `app_settings` | 앱 전역 설정 키-값 저장소 (로그인 로고·세션 타임아웃 등) |
| `isms_policy_mappings` | ISMS-P 통제항목 × 보안 정책 매핑 (N:N, `policy_article_id` 가 NULL 이면 장 전체·값이 있으면 조 단위, isms_item_id+policy_id+policy_article_id UNIQUE) |
| `privacy_contractors` | 개인정보 처리 수탁사 기본 정보 (재수탁사 `sub_contractor`, v1.8.0) |
| `mail_config` | 발송 메일서버(SMTP) 설정 — 단일 행, ADMIN 전용 (v1.8.0) |
| `contractor_inspections` | 수탁사별 점검 이력 (v1.51.0) |
| `contractor_inspection_files` | 수탁사 점검 증적 파일 (v1.51.0) |
| `contractor_check_item_defaults` | 수탁사 점검항목 기본 템플릿 (20개 초기값, v1.52.0) |
| `contractor_check_items` | 조직 운영 점검항목 목록 (v1.52.0) |
| `contractor_checks` | 연도별·수탁사별 점검 헤더 (v1.52.0) |
| `contractor_check_results` | 점검항목별 결과 (통과/미흡/해당없음/미점검, v1.52.0) |
| `privacy_processing_activities` | 개인정보 처리업무(처리현황) — 목적·항목·보유기간·처리근거·업무흐름도·라이프사이클 |
| `privacy_files` | 개인정보파일대장 — DB 테이블·민감정보/고유식별정보 포함 여부·보유 건수 |
| `privacy_consents` | 수집·이용 동의서 (버전·필수/선택·이용목적·처리근거) |
| `privacy_consent_versions` | 동의서 개정 버전 이력 (자동 증가·삭제 시 하위버전 롤백) |
| `privacy_provisions` | 제3자 제공·공동이용·국외이전 (`provision_type`) |
| `privacy_retentions` | 보유기간 관리 — 만료예정일·삭제예정일·연장사유·자동알림 |
| `privacy_disposals` | 파기계획·승인·이력·증적 (`retention_id`로 보유기간 항목 연계) |
| `privacy_dpia` | 개인정보 영향평가(DPIA) — 체크리스트·위험도·개선계획·완료보고 |
| `privacy_dpia_files` | DPIA 보고서 첨부파일 (구분별 다중 첨부, v1.12.0) |
| `privacy_breaches` | 개인정보 유출사고 — 인지일시·신고기한(72h)·통지·관계기관 신고·재발방지 |
| `privacy_rights_requests` | 정보주체 권리행사 — 열람/정정/삭제/처리정지/동의철회, 처리기한(10일) |
| `privacy_safeguards` | 개인정보 보호조치 관리현황 (`safeguard_type` 7종) |

---

## 릴리즈 히스토리

| 버전 | 주요 변경 |
|------|-----------|
| [v1.48.0](release/v1.48.0/RELEASE_NOTES.md) | **[플랫폼 업그레이드]** 프론트엔드 라이브러리 최신화 — **Vite 8·Tailwind CSS 4·vue-router 5·Pinia 4**·VueUse 15·marked 18, 빌드 Node 24, vue-i18n·DOMPurify 등 **알려진 취약점 6건 해소**, 잠금 파일 기준 빌드(`npm ci`) — **지원 브라우저 상향(Chrome 111·Safari 16.4·Firefox 128 이상)**, 백엔드 기능·DB 변경 없음 |
| [v1.47.2](release/v1.47.2/RELEASE_NOTES.md) | **[보안 수정]** 문서 변환 서버(gotenberg)의 **Java4Shell(CVE-2026-114938)** 대응 — 공식 이미지(8.40.0)에 든 취약 JRE 를 수정 버전 Temurin 21.0.13.1+2 로 교체 — 백엔드·화면·DB 변경 없음, **gotenberg 이미지 재빌드 필요** |
| [v1.47.1](release/v1.47.1/RELEASE_NOTES.md) | **[보안 수정]** **Java4Shell(CVE-2026-114938)** 대응 — 백엔드 실행 JDK 를 수정 버전 `eclipse-temurin:21.0.13.1_2-jre-alpine` 으로 고정(버전 없는 태그로 옛 이미지가 쓰이는 것 방지), 라이브러리 최신화(jjwt 0.13.0·POI 6.0.0·PDFBox 3.0.8·commons-compress 1.28.0·jsoup 1.24.1·OpenPDF 1.4.3) — 코드·화면·DB 변경 없음 |
| [v1.47.0](release/v1.47.0/RELEASE_NOTES.md) | **[플랫폼 업그레이드]** 백엔드 **Spring Boot 3.5.16 → 4.2.0**(Spring Framework 7.1·Security 7.2·Hibernate 7.4·Jackson 3·Tomcat 11), jasypt 5.0.0, 빌드 Gradle 8.14 — Jackson 3 패키지 전환·제거된 API 교체, 백업 파일 형식 호환 유지, Spring4Shell·Log4Shell 해당 없음 확인 — 화면·DB 변경 없음 |
| [v1.46.1](release/v1.46.1/RELEASE_NOTES.md) | **[보안 수정]** 웹 취약점 점검(ZAP) 경고 조치 — 정적 파일 응답에 보안 헤더(CSP·X-Frame-Options·Permissions-Policy) 누락 수정(nginx `add_header` 상속 끊김 → `more_set_headers`), 미사용 Google Fonts 외부 스타일시트(SRI 없음) 제거 — 백엔드·DB 변경 없음 |
| [v1.46.0](release/v1.46.0/RELEASE_NOTES.md) | **[보안 강화]** 공격 탐지 **타르핏**(차단 IP 에 3~15초 지연 + 가짜 목록 응답, 쓰기는 503·로그인은 401, 기본값 — 설정에서 즉시 차단 선택), **미끼 데이터 재사용 탐지**(`HONEY_DATA`, 서명된 가짜 레코드 ID 재조회 시 심각·자동 차단), 화면 파일 **SRI**(sha384 integrity) — DB 변경 없음 |
| [v1.45.3](release/v1.45.3/RELEASE_NOTES.md) | **[보안 강화]** **관리자 MFA 필수 기본 켜짐**(저장값이 없으면 켜짐, MFA 미등록 관리자는 등록 전까지 변경 작업 403), 개발자 도구 단축키(F12·Ctrl+Shift+I/J/C) 차단, 우클릭 메뉴 차단(입력칸 제외) — DB 변경 없음 |
| [v1.45.2](release/v1.45.2/RELEASE_NOTES.md) | **[보안 수정]** 초기 비밀번호 변경을 **서버에서 강제**(변경 전 계정은 업무 API 403, 같은 비밀번호 재사용 거절), 비밀 키 교체 지원 `PI_ENCRYPTION_KEY_PREVIOUS`(이전 키로 복호화 후 기동 시 재암호화, 비상연락망 연락처 대상 추가), CSP `script-src` 인라인 차단·`base-uri`·`form-action`, 로그인 화면 버전 표기 제거, 소스맵 비활성 명시, 소스 보기 단축키 새로고침 — DB 변경 없음 |
| [v1.45.1](release/v1.45.1/RELEASE_NOTES.md) | 소스 취약점 점검 **점검 이력 일괄 삭제** — 목록 앞 체크박스(머리글로 현재 페이지 전체 선택)와 **선택 삭제 (N)** 버튼, `DELETE /api/source-scan/scans?ids=` (MANAGER+, 최대 500건, 건별 감사 로그), 공격 탐지 화면 라벨의 SAST 하드코딩 비밀 오탐 2건 정리 — DB 변경 없음 |
| [v1.45.0](release/v1.45.0/RELEASE_NOTES.md) | **공격 탐지(자동화·AI) 신설**(보안 운영 > 공격 탐지) — 허니팟(공격 도구 경로·robots.txt/숨김 링크 미끼 경로), **LLM 에이전트 미끼 지시문**, 허니토큰·미끼 계정, **행위 점수**(속도·간격 균일성·404/403 열거·오류 후 즉시 재시도·429 초과·도구/AI 크롤러 UA, 1분 주기), 심각 등급 **IP 자동 차단**·허용 목록(CIDR), 메일·Slack·수신함 알림, 침해사고 전환. 보완: **IP 단위 로그인 차단**(크리덴셜 스터핑), **출발지 IP 위조 방지**(X-Real-IP 기준), **관리자 MFA 필수** 옵션, nginx 429 표본 보고. 신규 테이블 `detection_events`·`detection_blocked_ips`(자동 생성), 메뉴 권한 `attack_detection` |
| [v1.44.2](release/v1.44.2/RELEASE_NOTES.md) | **[보안 수정]** CodeQL 재검사 잔여 조치 — 관리자 승인/거부 링크 결과 화면 **저장형 XSS 수정**(사용자 이름·이메일 HTML 이스케이프)·예외 메시지 노출 제거, 법제처 프록시 예외 메시지 노출 제거, 정책 문서 장 제목 분석 **ReDoS 잔여 1건 제거**(정규식 → 대시 위치 탐색), CI 워크플로 기본 `permissions: contents: read`, SSRF 3건·CSRF 오탐 처리 — DB 변경 없음 |
| [v1.44.1](release/v1.44.1/RELEASE_NOTES.md) | **[보안 수정]** CodeQL·Dependabot·시크릿 스캔 심각/높음 조치 — **SSRF 차단**(관련 사이트 수집: 루프백·클라우드 메타데이터·사설망 주소와 그쪽 리다이렉트 차단, 홉마다 재검사, 폐쇄망용 `RELATED_SITE_ALLOW_PRIVATE_NETWORK`; 법제처 프록시 `target`·`mst` 파라미터 주입 차단), **ReDoS 17건 제거**(정책 문서 추출·장/조 분석·SAST 규칙·문자셋 탐지·비밀번호 검사, 비밀번호 최대 128자), **프론트 의존성 업데이트**(axios 1.21·dompurify 3.4.17·vue 3.5.45·vue-i18n 11·SheetJS 0.20.3·vite 6), 도움말 HTML 속성 이스케이프 보강, CSRF·Slack 웹훅 예시값 오탐 처리. 소스코드 점검 **Dependabot 조회 실패(page 파라미터 400) 수정**, CodeQL Java 분석용 **Gradle Wrapper 8.10.2** 추가 — DB 변경 없음 |
| [v1.44.0](release/v1.44.0/RELEASE_NOTES.md) | ISMS-P 증적관리 **항목별 전년도 증적 가져오기**(통제항목 팝업에서 이 항목의 이전 연도 증적을 연도별로 골라 복사 — 첨부파일 실물 복제·현재상태/의견 선택 복사, `📋 N년 증적 가져옴` 표시, 가져오기 초기화 대상 포함), **증적 유효기간**(코드관리 `ISMS-P 101항목` 에서 항목별 설정 1개월~3년, 만료일 = 증적 기준일 + 유효기간 — 새 첨부파일 업로드 시 갱신·전년도 복사 시 원본 기준일 승계, 증적관리 목록 `증적 유효기간` 열·`유효/D-n/만료` 배지·**만료·임박 필터**, 팝업 항목 정보·증적별·수정 화면에 만료일 표시) — DB 자동 반영(마이그레이션 불필요) |
| [v1.43.1](release/v1.43.1/RELEASE_NOTES.md) | 보안정책관리 **문서번호 자동 부여**(비워 두면 분류 키워드 + 일련번호 — 규정 REG·지침 GDL·가이드 GDE·절차서 PRC·매뉴얼 MNL·기타 ETC, 예: `REG-001`, 직접 입력 번호도 이어서 채번·중복 번호 거부·분류 변경 시 번호 유지, 등록 화면에 부여될 번호 미리보기, 기존 미입력 문서는 기동 시 자동 채번), **기타 분류 추가** — **마이그레이션 필수** `v1.43.1_policy_doc_other_category.sql` |
| [v1.43.0](release/v1.43.0/RELEASE_NOTES.md) | **보안정책관리 신설**(정보보호 관리체계 > 보안 정책 아래 — 규정·지침·가이드·절차서·매뉴얼 분류 탭, 정책 문서별 **버전(제정·개정·폐지)·개정사항을 파일 단위로 관리**, 제·개정일·시행일·승인자·개정 사유·주요 개정사항, 버전 자동 증가·중복 거부·파일 교체, 현행본 폐지 시 문서 상태 자동 폐지, 첨부 문서 **뷰어 열람**(DOC·PPT 는 PDF 변환), **승인자·관리 담당자는 등록 사용자에서 선택 또는 직접 입력**), RBAC 메뉴 키 `policy_management`(서버 검사, MANAGER 자동 부여·기존 설치 USER 는 권한관리에서 읽기 지정), 메뉴순서 저장 환경에서 **신규 메뉴가 맨 아래로 가던 문제 개선** — DB 자동 생성(마이그레이션 불필요) |
| [v1.42.3](release/v1.42.3/RELEASE_NOTES.md) | **[보안 수정]** 외부 제보(유\*우님) 조치. **A01 권한 누락** — 위협관리 추가·수정·삭제·기본값 불러오기, 취약점 등록·댓글 작성/수정/삭제, 보안성 심의 요청·첨부 교체, 인시던트 등록에 서버 권한 검사가 없어 메뉴 권한이 없는 USER 도 API 로 등록·변경할 수 있었다. `@menuAuth.canWrite/canDelete` 검사 추가, `@menuAuth.canRead(...)` 신설해 위협·취약점·보안성 심의·인시던트 조회도 메뉴 권한 검사(위험평가·대시보드 메뉴로도 허용). 라우터가 메뉴 권한 없이 화면 진입을 허용하던 문제 수정. **Formula Injection** — `= + - @`·탭·CR 로 시작하는 값을 xlsx 는 quotePrefix 서식(`SpreadsheetSafe.protect`), CSV·브라우저 생성 xlsx 는 `'` 접두로 텍스트 고정, 퀴즈 일괄등록은 `'` 자동 제거. DB 변경 없음 |
| [v1.42.2](release/v1.42.2/RELEASE_NOTES.md) | **[보안 수정]** OWASP Top 10 자체 점검 결과 조치. **A01 권한 누락** — ISMS-P 증적 등록·수정·삭제·일괄 가져오기, 월간 보안점검 쓰기·삭제(월 전체 삭제 포함)에 서버 권한 검사가 없어 일반 USER 도 API 로 변조·삭제할 수 있었다. 화면과 같은 메뉴별 권한(`@menuAuth.canWrite/canDelete`)으로 검사해 커스텀 Role 부여 권한은 유지. 보안성 심의 첨부 교체는 요청자 본인·ADMIN·MANAGER 만, 요청자는 완료 후 불가. `/app-settings` 는 ADMIN 외에 `lawApiKey`·`backup.default.password` 를 가림. **A02 암호화** — `users.mfa_secret`·`mail_config.password`·`security_integrations.api_key`·`github_config.token` AES-256-GCM 암호화(재기동 시 기존 평문 자동 암호화). 기동 비밀 점검을 모든 시더·백필보다 먼저 실행하고 차단/권고로 분리, `.env.example` 의 `SECURITY_FAIL_ON_INSECURE_SECRETS=true`(자동 생성 체험용 `.env` 는 false). **A07** Okta ID 토큰 `aud` 검증 — **마이그레이션 필수** `v1.42.2_secret_column_encryption.sql` |
| [v1.42.1](release/v1.42.1/RELEASE_NOTES.md) | **[보안 수정]** 모의훈련 악성메일 템플릿 미리보기 XSS(저장형 XSS) 취약점 패치 — 템플릿 미리보기가 본문 HTML을 검증 없이 `v-html`로 렌더링해, 조작된 템플릿을 열람하면 삽입된 스크립트가 실행되고 `localStorage`의 JWT가 노출될 수 있었다. `DOMPurify.sanitize()`로 정제 후 렌더링하도록 수정. 프론트엔드 전용, DB 변경 없음 |
| [v1.42.0](release/v1.42.0/RELEASE_NOTES.md) | **ISMS 결함관리 신설 + 보안 결함사항 연동** — 정보보호 관리체계 > ISMS 결함관리에서 ISMS-P 심사 결함을 **연도별**로 관리한다(심사구분·결함구분·중요도·인증기준 101항목 선택·결함 내용/원인/조치 계획/조치 내용/재발방지 대책·조치기한·담당자·첨부, 상태 4단계와 기한초과 표시, 조치율 요약 카드, CSV). 연도당 **결함 조치 보고서** 1건(심사 개요·총평·본문·종합의견·원본 첨부). 등록한 결함은 **보안 결함사항에 `sourceType=ISMS_DEFECT` 로 자동 반영**(1:1, 수정·삭제 동기화, 기동 시 누락분 보충)되며 그 화면에서는 읽기 전용이다. 보안 결함사항에 출처 열·필터 추가, 드롭다운 필터가 `page=[object Event]` 로 400 을 내던 문제 수정. RBAC 메뉴 키 `isms_defects`. DB: `isms_defects`·`isms_defect_reports` 신규, `security_findings.source_type/source_defect_id/source_label` — **마이그레이션 필수** `v1.42.0_isms_defect.sql`·`v1.42.0_security_finding_source.sql` |
| [v1.41.0](release/v1.41.0/RELEASE_NOTES.md) | **보안성 심의 결과 보고서(PDF)** — 심의가 **완료된 건**을 보안 운영 > 보안성 심의 화면에서 바로 **미리보기·인쇄·다운로드**한다. 목록에서는 완료 행의 상태 옆 `보고서` 링크, 상세에서는 심의 결과의 `결과 보고서` 버튼(미리보기)·`PDF 내려받기`(바로 저장, 파일명에 심의 제목 포함)로 연다. 구성은 표지(제목·회사명·대상 시스템·심의일) → **심의 결과 배너**(승인 초록·조건부 승인 노랑·반려 빨강, 심의자·심의일시) → `1. 심의 개요`(심의 구분·요청 부서·요청자·요청일·오픈 예정일·설계서 첨부·개인정보 처리·외부 공개와 구축·변경 개요) → `2. 검토 결과 요약`(항목·적합·부적합·해당없음·미검토 타일과 검토 영역별 현황표, 부적합은 붉게 강조) → `3. 설계 검토 체크리스트`(영역·항목·기준·결과·의견 전 항목) → `4. 심의 의견` → 심의자·심의일시·출력일. 세로 A4·나눔고딕 임베딩이라 인쇄물에서도 한글이 깨지지 않는다. 완료 전 상태에서는 결과·심의자가 확정되지 않아 `심의가 완료된 건만 보고서를 만들 수 있습니다.` 로 막는다. 다른 보고서와 달리 **로그인한 사용자면 받을 수 있다**(심의 상세 열람 권한과 동일). 공용 파일 미리보기 창에는 **인쇄** 버튼을 옵션(`printable`)으로 추가해 보고서 화면에서만 켜고, 브라우저 PDF 뷰어가 창 안 인쇄를 막으면 새 탭으로 대체한다. `GET /api/reports/security-reviews/:id/pdf`. DB 변경 없음 |
| [v1.40.0](release/v1.40.0/RELEASE_NOTES.md) | **ISMS-P 통제항목 매핑 일괄 다운로드·업로드** — **매핑 내보내기**로 현재 등록된 매핑 전체를 엑셀(`.xlsx`)로 내려받는다(매핑 1건 = 1행, 매핑이 없는 항목도 정책 열이 빈 행으로 포함돼 커버리지 확인 가능, `정책ID`·`조ID` 자동 채움, 시트 `매핑목록`·`입력규칙`·`정책·조 목록(참고)`). **일괄 업로드**(MANAGER+)는 빈 템플릿이나 내려받은 파일을 그대로 고쳐 올려 매핑을 한 번에 등록한다(`.xlsx`·`.csv`). 열 구성은 `항목코드`·`항목명(참고)`·`도메인(참고)`·`지침명`·`정책(장) 제목`·`조 표기`·`조 제목(참고)`·`정책ID(선택)`·`조ID(선택)` 로 내보내기·템플릿·업로드가 **같은 순서를 공유**한다. `조 표기`가 비면 장(章) 전체, 값이 있으면 그 조(條) 단위 매핑이며 대상은 **조ID → 정책ID → 제목** 순으로 해석한다(같은 제목의 장이 여러 건이면 지침명·정책ID로 구분, 못 가리면 그 행만 실패). 정책 열이 모두 빈 행은 매핑 없음으로 건너뛰고, 이미 있는 매핑은 중복 등록하지 않고 `중복`으로 센다. **기존 매핑 대체** 옵션을 켜면 파일에 나온 항목의 기존 매핑을 모두 지운 뒤 파일 내용으로 다시 등록해 **행 삭제 편집까지 반영**된다. 결과는 대상/등록/중복/실패 건수와 실패 행의 엑셀 행 번호·항목코드·사유로 표시되고 화면이 즉시 갱신된다. `GET /api/isms/mappings/export`·`GET /api/isms/mappings/template`·`POST /api/isms/mappings/import`. DB 변경 없음 |
| [v1.39.0](release/v1.39.0/RELEASE_NOTES.md) | **에러 로그 관리 신설**(관리 > 에러 로그 관리, ADMIN) — 프로그램 처리 중 발생한 오류를 자동 수집해 **확인 → 조치 → 정리**까지 화면에서 관리. 수집 대상은 **서버 오류(500)·업로드 실패·잘못된 요청 값**, **화면(브라우저) JavaScript 오류·미처리 Promise 거부**, **스케줄러 자동 작업 실패**. 적재는 별도 트랜잭션(`REQUIRES_NEW`)에서 수행해 원래 요청에 영향 없음. 요약 카드 4종(미확인·확인중·최근 24시간·전체 보관)과 **최근 7일 반복 오류 Top 5**(예외타입+메시지(숫자 제거)+최상단 스택+요청경로의 SHA-256 지문으로 묶음), 등급·발생위치·처리상태·검색어·기간 필터, 상세 팝업에서 요청 경로·응답 코드·사용자·IP·User-Agent·**스택트레이스 확인·복사**, 처리 상태(미확인/확인중/처리완료/무시)와 처리 메모 저장(처리자·일시 자동 기록, 감사 로그 `ERROR_LOG_*`), 엑셀 내려받기(최대 5,000건), 처리완료·무시 일괄 정리 및 7·30·90·180일 이전 정리, 보관기간(기본 90일) 초과분 매일 04:40 자동 정리(`ERROR_LOG_RETENTION_DAYS`·`ERROR_LOG_PURGE_CRON`). 화면 오류 수집기는 **로그인 상태에서만·접속당 20건·중복 1회**로 제한. 사용자명·접속 IP는 감사 로그와 동일한 개인정보 마스킹 적용. **없는 경로 요청 응답을 500 → 404 로 정정**(반복 호출로 로그가 뒤덮이지 않도록 적재 제외). 신규 테이블 `error_logs`, 마이그레이션 `v1.39.0_error_logs.sql` 권장 |
| [v1.38.0](release/v1.38.0/RELEASE_NOTES.md) | **보안문서 PPT·워드 미리보기** — 목록에서 파일명을 누르면 PPT(ppt·pptx·pps·pot·odp)·워드(doc·docx·odt·rtf)를 **서버가 PDF로 변환**해 팝업에서 그대로 열람(`GET /api/sec-docs/:id/preview`). 변환은 한글 폰트를 넣은 **Gotenberg 컨테이너**(LibreOffice)가 맡고 결과는 `preview/<원본경로>.pdf` 로 **캐시**되어 두 번째부터 즉시 표시, 문서·버전 삭제 시 캐시도 정리, 같은 문서 동시 열람은 경로별 잠금으로 **1회만 변환**. 첫 변환 대기용으로 nginx·axios 제한시간을 이 경로만 **180초**로 확대, 기본 **80MB** 초과는 다운로드 안내. `DOC_CONVERT_URL` 을 비우면 기능 off. **외부 연동 접속 오류 표시** — RSS 응답을 `{ items, errors }` 로 바꿔 **피드별 실패 사유**(DNS·타임아웃·연결 거부·SSL·HTTP 상태·형식 오류)를 대시보드에 표시(일부 실패해도 나머지 피드는 정상 표시), 법제처 프록시는 실패를 **502 + 사유**로 내려주고 **OC 코드 오류로 JSON 대신 HTML이 오던 경우**를 판별, 전용 타임아웃(연결 5초·읽기 20초) 적용 — 대시보드 법령 탭·법령검토 팝업(내장 조문 대체 안내)·업종 법령 검색에 사유 표시. 문서 변환 실패도 변환 서버 응답 코드·사유를 안내(500 대신). **보안용어집** 정의를 화면 폭에 맞춰 1~4단 배치·4줄 접기·더보기·전체 펼치기. **ISMS-P 통제항목 매핑** 정책 추가 패널 폭 확대·제목 줄바꿈. DB 변경 없음 (**RSS 응답 형식 변경으로 백엔드·프론트 동시 배포 필요**) |
| [v1.37.0](release/v1.37.0/RELEASE_NOTES.md) | **지침 문서(PDF·DOCX) 자동 등록** — 보안 정책 목록 `지침 문서 등록` 으로 지침 문서 1개를 올리면 **장(章)별 정책으로 나눠 등록**하고 각 장의 **조(條)까지 자동 세분화**. 제목을 `지침명 - 제N장 장제목` 으로 맞춰 기존 경로와 동일하게 지침명·장 컬럼과 조 레코드가 채워짐. **미리보기(dryRun)** 로 장·조 개수를 먼저 확인, 같은 제목의 장은 **본문만 갱신**해 조 재사용 → **ISMS-P 조 단위 매핑 유지**. **목차·쪽번호·머리말·꼬리말 자동 제외**(목차 머리글부터 본문 재등장 지점까지 + 점선·쪽번호가 붙은 차례 줄, 쪽번호 없는 목차도 처리, 제외 줄 수 안내). PDF 추출은 PDFBox 3.0.3 (**의존성 추가**, 스캔 이미지 PDF·hwp·구형 doc 미지원). **개별 정책 문서 파일로 등록** — 등록 팝업에서 문서를 고르면 제목·본문 자동 채움(기존 입력은 덮어쓰기 확인). ISMS-P 통제항목 매핑 **조 번호·조 제목 검색**(`제5조`·`접근권한`) 후 **원클릭 조 매핑**, 지침>장 경로 표시·매핑됨 비활성·상위 30건·250ms 디바운스. `POST /api/policies/documents/extract`·`/import` 신규, `GET /api/policies/articles` 검색범위 `HEADING`(조 표기+조 제목) 추가. DB 변경 없음 |
| [v1.36.0](release/v1.36.0/RELEASE_NOTES.md) | **ISMS-P 이행 가이드에 예시 증적자료명 추가** — 증적관리 통제항목 팝업의 `💡 이행 가이드` 아래에 `📄 예시 증적자료` 목록을 표시(101개 항목 전부에 항목당 5건, 총 505건 기본 제공, 연도 무관 항목 속성, 가이드 편집 중에도 표시). `isms_items.evidence_examples` 컬럼에 **이행 가이드와 분리 저장**해 가이드 문장을 다시 쓰거나 비워도 예시가 유지됨. 관리 > 코드관리 `ISMS-P 101항목` 탭에 **예시 증적자료명 입력란**(한 줄에 자료명 하나)과 **건수 열** 추가. 일괄등록 Excel `증적입력` 시트 맨 뒤 `예시 증적자료(참고)` 열과 `항목목록(참고)` 시트 열 추가 — **읽기 전용 참고 열이며 기존 0~5 열 순서를 유지해 이전에 내려받은 템플릿도 그대로 업로드 가능**. `GET /api/isms/items(/:id)` 응답·`PATCH /api/isms/items/:id/defaults` 요청에 `evidenceExamples` 필드 추가. 값은 기동 시 빈 항목에만 채움(seed-when-empty) — 마이그레이션 `v1.36.0_isms_evidence_examples.sql`(컬럼 코멘트용, 미적용 시 ddl-auto 가 컬럼 생성) |
| [v1.35.1](release/v1.35.1/RELEASE_NOTES.md) | **알기쉬운 보안사례집 사례 30개로 확대** — 기존 10개에 20개 추가(랜섬웨어·공용 와이파이·USB/개인 클라우드 반출·링크 공유·화면 잠금·스미싱·퇴사자 계정·개인정보 파기 기록·메신저 파일 공유·보안 패치·오픈소스 취약점·접속기록 점검·협력업체 계정 공유·재택근무·개인 메일 전송·테스트 데이터·화면 캡처·암호화와 권한·사고 신고·AI 생성 코드), 기존 사례 본문은 유지. **경영진 탭 Part 순서 오류 수정** — 하위 머리글이 없는 Part 5·6 이 문서 맨 앞의 무그룹 항목과 같은 묶음으로 합쳐져 Part 1 앞에 표시되던 문제를, 그룹 이름이 아니라 **이어진 항목만** 묶도록 바꿔 문서 순서를 그대로 따르게 함. DB·API 변경 없음 |
| [v1.35.0](release/v1.35.0/RELEASE_NOTES.md) | **알기쉬운 보안사례집 신설**(보안 가이드 및 자료 > 보안용어집 아래) — 전 임직원용 **30개 사례**(피싱·비밀번호 재사용·MFA·세션 탈취·권한 분리·인증과 인가·API Key·로그 속 개인정보·SQL 인젝션·생성형 AI·랜섬웨어·공용 와이파이·자료 반출·공유설정·화면 잠금·스미싱·퇴사자 권한·개인정보 파기·메신저 공유·패치·오픈소스·접속기록·협력업체 계정·원격근무·개인 메일·테스트 데이터·화면 캡처·암호화와 권한·사고 신고·AI 생성 코드)와 **경영진 보안 투자 36개 항목**(질문 15선·예산 7원칙·인력 논리·이사회 1페이지 템플릿, Part 1~7 그룹) 2개 탭. 카드 목록 → 상세 팝업(←/→ 앞뒤 이동·Esc), 제목+본문 통합 검색. 본문은 `docs/security-cases-*.md` 단일 원본을 프론트 빌드 시 `public/help/` 로 복사해 읽으며 **DB·API 없음**, RBAC 메뉴 키 `security_cases` 추가(MANAGER 자동 보충, 기존 USER 는 권한관리에서 수동 허용). **목록을 모니터 화면 높이에 맞게 표시** — 표 시작 위치부터 창 아래까지 남는 높이와 실제 행 높이를 재서 한 화면에 들어갈 만큼만 조회(`useFitPageSize` 컴포저블). 보안정책·조문검색·자산·인시던트·취약점·보안성심의·소스취약점점검·SBOM·사용자관리·문제은행은 창 크기 변경 시 첫 행 순번을 유지한 채 재조회하고, 건수를 직접 고르는 화면(감사로그·성능관리·보안문서·위험평가·위험처리)은 기본값만 맞춤(위험평가·위험처리에 `화면 맞춤` 선택지 추가). **대시보드 보안법령정보 뉴스 여백 축소** — 요약이 감춰지는 피드는 제목 한 줄만 남으므로 행 여백을 더 좁힘. **ISMS-P 통제항목 매핑 조(條) 단위 세분화** — `isms_policy_mappings.policy_article_id` 추가(NULL 이면 장 전체·값이 있으면 조 하나), 유니크 제약을 `(isms_item_id, policy_id, policy_article_id)` 로 교체(**마이그레이션 필수** `v1.58.0_isms_article_mapping.sql` — 옛 제약이 남으면 같은 장의 두 번째 조 매핑이 `Duplicate entry` 로 실패). 매핑 API `POST·DELETE /isms/items/:itemId/articles/:articleId` 추가, 장 전체 해제는 조 매핑을 건드리지 않음, `mappedPolicies[]` 에 지침·장·조 필드 확장. 화면은 후보 목록의 `조 N` 버튼으로 조문을 펼쳐 선택하고(장 전체와 조 동시 매핑·`매핑됨` 표시), 매핑 현황을 장 기준으로 묶어 `장 전체` 배지와 주황 조 칩으로 구분·해제 버튼 분리, 조 칩 클릭 시 해당 조가 펼쳐진 상태로 미리보기. **정책 본문 수정 시 조 레코드 재사용** — 조 표기 기준으로 기존 레코드를 갱신해 본문을 고쳐도 매핑이 유지되고, 삭제된 조만 연쇄 정리 |
| [v1.34.0](release/v1.34.0/RELEASE_NOTES.md) | **보안 정책 지침·장·조 세분화** — 정책 1건을 장(章)으로 보고 본문의 `### 제N조(제목)` 머리글을 조(條) 단위로 자동 세분화. 제목 `개인정보보호 지침 - 제1장 총칙` 에서 지침명·장 번호·장 제목을 분리해 정규화 컬럼에 저장(부칙·가지번호 `제3조의2`·`<개정 …>` 표기 인식, 조 머리글이 없으면 본문 전체를 "전문"으로 보존), 정책 저장·엑셀 일괄 등록 시 자동 재세분화, `policies` 컬럼 4종·`policy_articles` 신규 테이블(ddl-auto 자동 반영, 선택 마이그레이션 `v1.57.0_policy_articles.sql`). **조문 검색 탭** — 검색 범위 6종(전체·본문·조 제목·지침명·장 제목·조 표기), 지침 → 장 → 조 번호 계단식 필터, 검색어 강조와 주변 본문 미리보기, 지침→장→조 고정 정렬, 소속 장 전체 보기, 조문 재등록(MANAGER+). **정책 상세 조문별 보기** — 접이식 조 목록/전체 원문 전환·모두 펼치기. **ISMS-P 증적 팝업 이전/다음 항목 이동** — 하단 버튼·제목 옆 `‹ 3 / 101 ›`·←/→ 키(입력 중에는 미동작), 현재 필터 순서 유지. **통제항목 매핑 정책 후보 10건 제한 해제** — 전체 후보 스크롤 목록·건수 표시, 지침명·장 제목으로도 검색 |
| [v1.33.1](release/v1.33.1/RELEASE_NOTES.md) | **문서 전용** — 사용자 매뉴얼 화면 캡처 갱신(위험평가 카테고리·대상자산유형, 모의훈련 신고 열·새로고침 아이콘, 훈련별 엑셀 버튼 반영 6종 재촬영 + BCP 훈련 결과 팝업·보안문서 등록 팝업 2종 신규) 및 README 업그레이드 절에 **운영 배포 시 주의사항** 추가(DB 백업 우선, 마이그레이션 백엔드 재기동 전 수동 적용, `db/init` 은 신규 설치 전용, nginx 설정 변경 시 frontend 재빌드 필수, 업로드 한도 nginx·백엔드 동시 조정, 시더는 비어 있을 때만 동작, 배포 후 기동 로그·하드 새로고침, 롤백해도 DB 마이그레이션은 되돌아가지 않음). 애플리케이션 코드·DB 변경 없음 |
| [v1.33.0](release/v1.33.0/RELEASE_NOTES.md) | **위험평가 카테고리·대상자산유형 표시** — 위험평가·위험 처리 계획 목록과 엑셀에 위협의 카테고리·대상자산유형을 평가 시점 스냅샷으로 표시(자산유형은 코드값 대신 한글 라벨), `risk_assessments` 컬럼 추가·백필 **마이그레이션 필수**. **모의훈련 신고 집계 동작** — 신고를 기록하는 경로가 없어 항상 0이던 문제 해결: 신고 추적 엔드포인트·`{REPORT_URL}` 치환 변수·메일 하단 신고 링크 자동 첨부·신고 완료 안내 페이지 추가, 목록에 `발송/열람/클릭/신고` 표시와 훈련별 상태 새로고침 버튼. **훈련별 엑셀 내려받기** — 교육·훈련 결과 3개 탭(교육·모의훈련·BCP)과 BCP 훈련 결과 팝업에서 훈련 1건 단위 결과 엑셀 다운로드. **보안문서 PPT 업로드 실패 수정** — 업로드 요청 30초 타임아웃 해제, 용량 한도 50→100MB(nginx 포함), 확장자·용량 거절이 원인 없는 500으로 묻히던 문제를 400/413+사유 응답으로 수정, PowerPoint 계열(pptm·ppsx·pot 등)·hwp·odf 확장자 허용, 파일 선택 즉시 사전 검증 |
| [v1.32.2](release/v1.32.2/RELEASE_NOTES.md) | **법령 개정 위젯 조회 실패 버그 수정** — 등록된 법령을 최대 4개씩 동시 조회해 12시간 캐시하는 과정에서, 특정 법령의 조회가 일시 실패(네트워크·law.go.kr 응답 지연 등)해도 "개정 이력 없음"과 구분하지 못하고 똑같이 캐시해 조회 기간을 늘려도 그 법령만 계속 목록에서 빠지던 문제. `legalApiService.js`의 `fetchLawMeta`가 요청 실패 시 예외를 던지도록 바꿔 "결과 없음"과 구분하고, `DashboardView.vue`는 실패 항목을 캐시하지 않고 다음 로드 시 재시도. 이미 잘못 캐시된 항목은 브라우저 콘솔 `localStorage.removeItem('legal-meta-cache-v1')` 후 새로고침하면 즉시 해소(최대 12시간 후 자동 만료로도 해소). Excel 다운로드·법령검토 모달은 동작 변화 없음. 백엔드·DB 변경 없음 |
| [v1.32.1](release/v1.32.1/RELEASE_NOTES.md) | **법제처 Open API 연결 테스트** — 관리>설정관리>API 연동에서 키 등록 후 **연결 테스트** 버튼으로 OC 코드 유효성을 바로 확인(`POST /api/law-proxy/test`, ADMIN, law.go.kr에 실제 검색 요청). 대시보드 법령 개정 위젯이 비어 보일 때 "키가 잘못됨"과 "기간 내 개정 이력 없음"을 구분할 수 없던 문제 대응. **설정값 공개 API 민감정보 노출 차단** — 로그인 화면 로고용으로 인증 없이 열려 있던 `GET /api/public/app-settings`가 `lawApiKey` 등 **전체 설정값을 그대로 반환**하던 문제 수정. 로그인 화면에 필요한 `login_logo`·`login_logo_text`·`session_timeout_minutes`·`menu_order` 화이트리스트만 반환하도록 제한하고, 로그인 후 화면(설정관리·대시보드 등) 8곳은 신규 인증 엔드포인트 `GET /api/app-settings`로 이전. DB 스키마 변경 없음 |
| [v1.32.0](release/v1.32.0/RELEASE_NOTES.md) | **화면 넓게 보기(좌측 메뉴 접기)** — 좌측 메뉴를 숨겨 본문을 화면 전체로 사용. 로고 옆 **«** 버튼으로 접고, 접힌 상태에서는 화면 왼쪽 가장자리의 **»** 탭으로 다시 열며, 단축키 `Ctrl+\` 와 환경설정 > 화면 탭의 **화면 넓게 보기** 스위치로도 전환. 상태는 localStorage 에 저장(사용자·브라우저별), 모바일·태블릿은 기존 햄버거 오프캔버스 방식 그대로 유지. 구현상 사이드바를 데스크톱에서도 `fixed` 로 두고 본문은 **margin** 으로 자리를 비움(padding 이면 가로 스크롤 시 본문이 사이드바 밑으로 들어감). **브라우저 탭 제목에 설정 로고 텍스트 적용** — 설정관리 `login_logo_text` 를 `<로고 텍스트> — 정보보호 포탈` 형태로 반영하고 기본 제목의 옛 제품명(SecPortal)을 교정. 개인 설정에 값이 없을 때 `'monosun'` 하드코딩 기본값이 **DB 설정을 가리던 버그 수정**(개인 설정 → DB 설정 → KSecPortal 순). **사용자 매뉴얼 화면 캡처 전면 갱신** — v1.4.0 이후 방치된 스크린샷 36개 교체, 그림이 없던 화면 8개(소스 취약점 점검·보안성 심의·운영현황관리·비상연락망·보안용어집·관련 사이트·재해복구/BCP 훈련·성능관리) 추가. 백엔드·DB 변경 없음 |
| [v1.31.0](release/v1.31.0/RELEASE_NOTES.md) | **위협 기본 항목 항목별 필터·선택 삭제** — 관리>코드관리>위협 기본 항목의 통합 키워드 검색을 **컬럼별 필터 6종**(Risk ID·위협명 부분일치, 유형·카테고리·발생가능성·잠재영향 셀렉트)으로 교체. 카테고리 옵션은 선택한 유형에 종속되고 조건은 AND 결합, `검색 결과 N건 / 전체 M건`과 필터 초기화 제공. **체크박스 선택 삭제** 신설 — 제목줄 체크박스가 **현재 검색된 결과 전체(모든 페이지)** 를 선택하며 일부 선택 시 indeterminate 표시, 선택 바에서 일괄 삭제(`POST /api/threats/defaults/bulk-delete`, ADMIN, `deleteAllInBatch` 1회 처리). 보이지 않는 행의 오삭제를 막기 위해 필터 변경 시 선택 해제. **Slack 소켓 모드 연동** — 관리>설정관리>시스템 설정의 승인 알림에서 Webhook 외에 **소켓 모드**(봇 토큰 `xoxb-`·앱 레벨 토큰 `xapp-`·발송 채널) 선택 가능. 토큰은 마스킹 조회·빈 값 유지·`-` 삭제 규칙(SMTP 비밀번호와 동일), **연결 테스트**(`auth.test`→`apps.connections.open`→채널 테스트 발송, `POST /api/admin/notification-config/slack/test`) 제공. 발송은 소켓 모드 앱도 Web API `chat.postMessage` 를 사용(상시 WebSocket 리스너는 두지 않음). **내부감사 상세 팝업화** — 오른쪽 드로어를 중앙 모달로 전환하고 **점검항목 클릭 시 항목 상세 팝업**(점검대상·결과·점검방법·발견사항·조치필요사항 전문) 추가. **위협 기본 항목 중복 정리(558→140건)** — 초기 시드의 `계정 탈취 #1` 식 전역 일련번호를 제외하면 동일 항목이 최대 6건씩 중복되던 문제를 정리(139개 중복 그룹, **418건 삭제**, 위협명 `#숫자` 제거). 유니크 제약을 `(name,type,category)`→**`(name,type,category,likelihood,impact)`** 로 확장하고 `loadDefaults` 판별 기준도 5개 키로 변경(이름만 비교하면 140건 중 14건만 복사되던 문제). 마이그레이션 `v1.31.0_threat_defaults_dedup.sql` **필수** |
| [v1.30.0](release/v1.30.0/RELEASE_NOTES.md) | **재해복구·BCP 훈련 신설** — 교육 및 훈련 > 재해복구·BCP 훈련 메뉴 추가. 재해 유형·난이도·**목표 RTO/RPO**·상황 설정과 **대응 단계**(담당 역할·수행 절차·목표 소요시간·판정 기준)로 구성된 훈련 시나리오 관리, **기본 시나리오 예제 7종**(정전·랜섬웨어·DB 장애 DR 전환·클라우드 리전 장애·사옥 화재·ISP 장애·개인정보 유출)을 seed-when-empty 초기화기(`BcpScenarioInitializer`)로 제공. 훈련 등록 시 시나리오 단계를 **훈련 시점 값으로 복사**해 이후 시나리오 수정이 과거 기록에 영향을 주지 않음. 도상훈련/시뮬레이션/실제 전환 방식, 계획→진행중→완료 전이, 단계별 성공/부분/실패·실제 소요시간 기록, 완료 시 **달성률 자동 산출**(성공 1.0·부분 0.5·실패 0)과 80%↑ 적합·60%↑ 보완필요·미만 부적합 판정, 목표 대비 실제 RTO 달성 여부. **교육·훈련 결과에 재해복구·BCP 훈련 결과 탭** 추가(요약 카드·단계 수행 누적 막대·실시 이력·총평/개선사항). **비상연락망 신설** — 보안 운영 > 비상연락망 메뉴 추가. 연락 그룹(내부 조직·외부 기관·협력사)과 **연락 순서(1차·2차…)**·비상 시 역할·24시간 연락 가능 여부 관리, **기본 연락 계통 6종**과 **외부 신고기관 4건**(KISA 118·경찰청 182·국정원 111) 자동 시드, 휴대전화·이메일 **AES-256-GCM 암호화 저장 + 목록 마스킹**, 사무실·대표번호는 원문 표시로 즉시 전화 연결. **마스킹 해제 권한의 화면 단위 예외** — `MANAGER_REVEALABLE_SCREENS`(현재 비상연락망)에 등록된 화면은 MANAGER도 해제 가능하되 **해제한 화면에서만 유효**하고 ADMIN 기존 동작은 불변, 감사로그 `PI_UNMASK` 기록 유지. 신규 테이블 6개(`bcp_*` 4개·`emergency_*` 2개, `ddl-auto` 자동 생성) + 마이그레이션 `v1.55.0_bcp_training.sql`·`v1.56.0_emergency_contacts.sql`. 사용자매뉴얼 8.8·14.1절 신설 |
| [v1.29.0](release/v1.29.0/RELEASE_NOTES.md) | **모의 악성메일 훈련 보강** — 훈련용 **기본 템플릿 예제 10종**(카테고리·난이도별)을 seed-when-empty 초기화기(`PhishingTemplateInitializer`+`PhishingTemplateDefaults`)로 제공. **열람/클릭 추적 401 오류 수정(중요)** — 추적 엔드포인트(`/api/phishing/track/{token}/open`·`/click`)가 Security 화이트리스트에 없어 열람·클릭이 전혀 기록되지 않던 문제를 `SecurityConfig` 에 `/phishing/track/**` GET 공개 규칙 추가로 해결. **설정관리에서 발송 메일서버(SMTP) 설정** — 라우팅되지 않던 SMTP UI를 관리>설정관리>시스템 설정 탭으로 이식(호스트·포트·계정·비번·STARTTLS·인증·활성화·테스트 발송), 기본값 폴백으로 나던 `Authentication failed` 해결. **전역 새로고침 버튼** — 사이드바·모바일 상단바에서 현재 라우트 재마운트로 화면 데이터만 재로딩. **KSecPortal 브랜딩 통일** — `phishing-awareness.html`·프론트 UI 문구의 SecPortal→KSecPortal(코드 식별자 제외). 신규 문서 `docs/phishing-training-manual.md` 및 사용자매뉴얼 14장 보강. DB 스키마 변경 없음 |
| [v1.28.1](release/v1.28.1/RELEASE_NOTES.md) | **SAST 오탐 억제** — 소스 취약점 점검이 취약점이 아닌 코드를 지적한 2건에 `// sast:ignore 사유` 주석 추가. `SecretsStartupCheck.DEFAULT_DB_PASSWORD`(CWE-798)는 인증용 비밀이 아니라 샘플 비밀번호 잔존 여부를 비교하는 탐지용 상수, `cweInfo.js` CWE-295 조치 안내 문구(CWE-295)는 TLS 설정이 아니라 화면 표시 텍스트. 규칙을 좁히는 대신 줄 단위 억제를 택해 실제 하드코딩·TLS 우회 탐지력을 유지. 동작 변화 없음 |
| [v1.28.0](release/v1.28.0/RELEASE_NOTES.md) | **목록 화면 개인정보 마스킹 적용** — 관리>코드관리>개인정보 유형별 항목관리에 등록한 **항목별 마스킹 방식**을 각 메뉴 목록 화면 표시에 실제로 적용. 정보주체 권리행사(정보주체명·연락처), 수탁사 관리(사업자등록번호·대표자·담당자·이메일·연락처), 사용자 관리(이름·이메일), 감사 로그(사용자명·접속 IP), 성능 관리(요청 IP), 교육·훈련 결과(이수자), 모의 피싱훈련(대상자·발송 이력·훈련 결과)에 적용. 마스킹 방식별 표시 규칙(부분/암호화=자리별 부분 마스킹, 전체·미수집=`(비노출)`, 해시=앞 4자리, 불필요=원문)과 항목 종류별 알고리즘 20종을 `utils/piMasking.js` 에 구현하고 기준은 `stores/piMasking.js` 가 `GET /api/codes/pi-masking` 으로 1회 로드·캐시. 기준 미등록 항목은 안전하게 부분 마스킹. **마스킹 해제는 ADMIN 전용**이며 해제 시 감사 로그 `PI_UNMASK` 기록(`POST /api/codes/pi-masking/reveal`), 등록·수정 모달과 담당자 선택 목록은 원문 유지. **개인정보 저장 컬럼 암호화** — `privacy_rights_requests`(정보주체명·연락처)와 `privacy_contractors`(사업자등록번호·담당자·이메일·연락처) 6개 컬럼을 **AES-256-GCM**(`PIENC1:` + Base64(IV‖암호문‖태그))으로 저장. JPA `AttributeConverter` 적용, 키는 `PI_ENCRYPTION_KEY`(미설정 시 Jasypt 마스터 키), 기동 시 남은 평문을 멱등 백필로 자동 암호화. 검색·정렬·로그인 키에 쓰이지 않는 컬럼만 골라 기능 영향 없음. 컬럼 길이 확대 마이그레이션 `v1.28.0_pi_column_encryption.sql` **필수** |
| [v1.27.0](release/v1.27.0/RELEASE_NOTES.md) | **개인정보 항목별 마스킹 기준** — 관리>코드관리>개인정보 유형별 관리에서 항목마다 마스킹 방식(부분/전체/암호화/해시/미수집/불필요)·마스킹 규칙(300자)·표시 예시를 등록. 목록에 배지·규칙·예시 열과 유형별 지정 현황(n/전체) 표시, 모달의 **권장 기준 불러오기**로 항목명 매칭 21종 권장값 자동 입력. 기본 개인정보 **86개 항목**에 법령 기준 마스킹 기본값을 `PiMaskingDefaultInitializer`(비어 있는 항목만 채움)로 자동 적용. `code_values` 에 `masking_type`·`masking_rule`·`masking_example` 추가. **백업 파일 비밀번호 확인 다운로드** — 서버 저장 백업을 받을 때 생성 비밀번호를 검증하고, **암호화 원본(.bak)** 또는 **암호 해제(.json)** 형식을 선택. 다운로드 시도는 백업 이력에 `DOWNLOAD` 로 기록(`POST /api/admin/backup/files/:filename/download`). **기동 시 비밀 값 보호** — 설정관리>보안 설정의 **설정값 암호화** 도구로 `ENC(...)` 생성, `.env` 의 `DB_PASSWORD_ENC`·`MAIL_PASSWORD_ENC`·`JWT_SECRET_ENC` 로 주입, 마스터 키 파일 주입(`*_FILE`), 기동 시 자동 보안점검(`SECURITY_FAIL_ON_INSECURE_SECRETS=true` 시 기동 중단) |
| [v1.26.0](release/v1.26.0/RELEASE_NOTES.md) | **성능관리 신설**(관리 메뉴, ADMIN) — 지연 기준(**기본 3초**, 화면에서 변경)을 넘긴 **화면 요청**과 **SQL**을 감사 로그처럼 기록·조회. 요약 카드·유형/검색어/최소 소요시간/기간 필터·페이징·행 펼침(전체 SQL 구문), 전체/7·30·90일 이전 삭제, 보관기간(기본 30일) 초과분 매일 03:20 자동 정리. 기록은 메모리 큐에 모아 5초 간격 일괄 저장하고, SQL 계측은 외부 라이브러리 없이 JDK 동적 프록시로 DataSource를 감싸 `execute*` 만 계측. 신규 테이블 `slow_logs`(ddl-auto), 설정은 `app_settings`의 `perf.*` 키, `/api/admin/performance/*` 추가 |
| [v1.25.1](release/v1.25.1/RELEASE_NOTES.md) | **위험평가 자산 자동 불러오기 — 자산유형 매칭** — 자산×위협 전조합 생성에서, **자산의 자산유형이 위협의 대상 자산유형 중 하나와 일치하는 조합만** 평가 항목으로 생성하도록 변경. 대상 자산유형이 없는 위협은 종전처럼 전 자산 적용(호환), 자산유형이 없는 자산은 대상 자산유형이 지정된 위협과 매칭 제외. 안내 문구·완료 메시지에 매칭 규칙 반영 |
| [v1.25.0](release/v1.25.0/RELEASE_NOTES.md) | **퀴즈 보기 E 추가(5지선다 지원)** — 문제은행·교육 문항의 보기를 A~E까지 입력 가능(A·B 필수, C~E 선택). 정답 지정 버튼도 A~E로 확장되고, 복수 정답·채점 규칙(정답 보기를 모두 정확히 선택)은 동일. 엑셀 일괄등록·다운로드 양식에 **보기E 열 추가(10열)** 및 정답 헤더를 `정답(A~E, 복수는 A,B 또는 AB)*` 로 변경하되, **보기E 열이 없는 예전 9열 양식도 헤더 자동 판별로 그대로 업로드** 가능. 문제은행 상세는 보기 A~E를 항상 표시하고 **내용 없는 보기는 `-` 로 표기**. `option_e` 컬럼 추가·`correct_answer` `VARCHAR(9)` 확장(마이그레이션 `v1.25.0_quiz_option_e.sql` 필요). **위협 카탈로그 대상 자산유형(복수 선택)** 신설 — 코드관리 `ASSET_TYPE` 값을 칩으로 복수 지정하고 목록 열·인라인 필터 제공, 기본 560개 위협에 자산분류 기준 사전 할당(`threats`·`threat_defaults`의 `asset_types`, 백필 `v1.25.0_threat_asset_types.sql`). **위협 카탈로그 Excel 다운로드**(전체/검색결과, 13개 항목) 신설 |
| [v1.24.0](release/v1.24.0/RELEASE_NOTES.md) | **퀴즈 복수 정답 허용** — 문제은행·교육 문항의 정답을 A~D 중 여러 개로 지정 가능. 저장 형식은 콤마 구분 정렬 문자열(`A,C`)이고 엑셀 일괄등록·다운로드도 같은 형식(`AC`처럼 붙여 써도 인식). 응시 화면은 복수 정답 문항을 **체크박스**로 표시하고 "정답을 모두 선택하세요" 안내를 노출하며, 채점은 **정답 보기를 모두 정확히 선택해야 정답**(집합 비교). 오답 리뷰도 복수 정답 기준으로 표시. `quiz_bank_questions.correct_answer`·`quiz_questions.correct_answer` 를 `VARCHAR(7)` 로 확장(마이그레이션 `v1.24.0_quiz_multi_answer.sql` 필요). **문제은행 문항 다운로드** 신설 — 전체/검색결과/선택 문항을 일괄등록 양식과 동일한 Excel로 저장해 그대로 재업로드 가능. **최초 로그인 비밀번호 변경 화면에 비밀번호 표시(눈 아이콘) 토글** 3개 입력란 모두 추가 |
| [v1.23.1](release/v1.23.1/RELEASE_NOTES.md) | 관련 사이트 화면 정리 — **2열 그리드 → 한 열 목록**, 게시물·소개문을 가져오지 못한 사이트는 본문·상태 영역 없이 **헤더 한 줄로 축약**(빈 안내 박스 제거), 게시물 행은 제목과 게시일을 한 줄에 나란히 배치하고 요약 1줄로 축소 |
| [v1.23.0](release/v1.23.0/RELEASE_NOTES.md) | **관련 사이트** 신설(보안 가이드 및 자료 > 보안용어집 아래) — 보안·개인정보 참고 사이트를 등록해 두고 **각 사이트의 최신 게시물을 최대 5건씩 가져와 카드로 조회**. RSS/Atom 피드를 읽고, 피드 주소를 비우면 홈페이지 `<link rel="alternate">` 에서 **자동 탐색**, 피드가 없으면 **og:description** 을 소개문으로 수집. EUC-KR 인코딩·`dc:date`·두 자리 연도 RFC-822·`meta http-equiv="refresh"` 첫 화면까지 대응하며, XML 파싱은 DOCTYPE·외부 엔티티 차단(XXE 방어). **매일 07:10 자동 수집**(`RELATED_SITE_CRON`)·전체/개별 새로고침, 사이트·게시물 통합 검색, 분류 필터, 미사용 포함 보기. 기본 사이트 15개(보호나라·KNVD·CISA·NVD·KISA·개인정보위·개인정보 포털·NCSC·금융보안원·법령정보센터·보안뉴스·데일리시큐·OWASP 등) seed-when-empty 제공. 신규 테이블 `related_sites`·`related_site_items`(ddl-auto), `/api/related-sites*` 추가, RBAC 메뉴 키 `related_sites`(45개) |
| [v1.22.2](release/v1.22.2/RELEASE_NOTES.md) | **권한관리 메뉴 권한 저장이 실패하던 문제 수정** — 기존 권한을 `clear()` 후 다시 넣는 방식이라 Hibernate 가 DELETE 보다 INSERT 를 먼저 실행해 `role_permissions.uk_role_menu`(role_id+menu_key) 유니크 제약과 충돌했음(`Duplicate entry '1-dash_risks'`). 이미 있는 권한은 **제자리에서 값만 갱신**하고 빠진 것만 제거·새것만 추가하도록 변경(기본 역할·사용자 지정 Role 공통). **업그레이드로 늘어난 메뉴가 MANAGER 에게 보이지 않던 문제 수정** — 시더가 비어 있을 때만 돌아 신규 메뉴 키가 기존 MANAGER 권한 행에 반영되지 않았음. 기동 시 **없는 메뉴만** 읽기·쓰기·삭제로 보충(관리자가 끈 메뉴는 유지, USER 는 대상 아님) |
| [v1.22.1](release/v1.22.1/RELEASE_NOTES.md) | 운영현황관리 요약의 **월별 계획 대비 이행 막대가 "월별 계획 대비 이행" 제목을 가리던 표시 오류 수정** — 막대 행에 고정 높이(40px)를 줬는데 실제로는 막대(최대 36px) + 월 숫자가 더 필요해 `items-end` 정렬에서 위로 넘쳐 라벨을 덮고 있었음. 막대 트랙 높이를 고정하고 월 숫자를 트랙 아래로 분리해 해결(기본 항목 45건을 불러와 계획 막대가 커질 때 특히 두드러짐) |
| [v1.22.0](release/v1.22.0/RELEASE_NOTES.md) | 보안 용어집 **엑셀 일괄등록** — 템플릿 다운로드(헤더·예시 2행·열 너비·틀 고정), **한글 용어를 키로 중복 판단**하고 파일 내 중복은 첫 행만 반영, **덮어쓰기 옵션**(해제 시 기존 용어 건너뜀 / 선택 시 갱신하되 **빈 칸은 기존 값을 지우지 않음**), 사용여부는 `Y/N·사용/미사용·true/false` 허용, 결과에 **전체·등록·갱신·중복제외·실패** 건수와 행별 사유 표시. `GET /api/glossary/bulk/template`·`POST /api/glossary/bulk?overwrite=` 추가, 공용 `BulkImportModal` 에 옵션 슬롯과 '갱신' 건수 표시 추가 |
| [v1.21.0](release/v1.21.0/RELEASE_NOTES.md) | **보안용어집** 신설(보안 가이드 및 자료 > 보안문서 아래) — 보안 실무·교육 용어 **178개 / 20개 분류**를 기본 제공하고 **통합 검색**(한글·영문·약어·분류·의미·키워드), **분류 필터**(분류별 건수 표시), **약어 색인**(87개), **키워드 태그 재검색**, 분류별 그룹 목록으로 조회. 관리 > 코드 관리에 **용어집** 탭 신설 — 한글 용어·영문 표기·약어·분류·의미·관련 키워드·정렬·사용 여부 CRUD(한글 용어 중복 방지, ADMIN 전용 쓰기). 신규 테이블 `glossary_terms`(ddl-auto) + seed-when-empty 초기화, `/api/glossary*` 추가, RBAC 메뉴 키 `glossary`(44개) |
| [v1.20.0](release/v1.20.0/RELEASE_NOTES.md) | 운영현황관리 **기본항목을 코드 관리로 이관** — 관리 > 코드 관리에 **운영현황 기본항목** 탭 신설(정보보호/개인정보보호 관리체계 전환, 구분·점검기준·주기·산출물·담당자·**월별 기본 계획**·정렬·사용 여부 CRUD, ADMIN 전용 쓰기). 운영현황관리 **항목 추가 시 점검 기준을 기본항목에서 선택**(구분별 optgroup, 선택 시 주기·산출물·책임자·실무자·월별 계획 자동 입력)하고 **목록에 없으면 직접 입력**으로 전환. **기본 항목 불러오기**가 코드 상수 대신 코드 관리의 **사용 중인** 항목을 원본으로 사용. 신규 테이블 `operation_status_defaults`(ddl-auto) + seed-when-empty 초기화(ISMS 45·PRIVACY 10), `/api/operation-status/default-items` 추가 |
| [v1.19.0](release/v1.19.0/RELEASE_NOTES.md) | **운영현황관리** 신설(보안 운영) — ISMS-P *정보보호 관리체계 운영현황표* 서식을 화면으로 옮겨 **연도별로 구성·관리**. 정보보호 관리체계(구분·점검기준·주기·보안적용 실적·책임자·실무자)와 개인정보보호 관리체계(점검항목·점검주기·상세내용) 2개 탭, **1~12월 계획/이행 매트릭스**(계획 ○ / 이행 ● / 계획 외 수행 ▲ 원클릭 토글), **기본 항목 불러오기**(정보보호 45개·개인정보보호 10개)·**전년도 구성 복사**(계획 승계·실적 초기화)·구분 단위 전체 삭제, 이행률·미이행·계획 외 수행·월별 계획 대비 이행 막대 요약. 신규 테이블 `operation_status_items`(월별 계획·이행을 12비트 마스크로 저장, ddl-auto), `/api/operation-status/*` 추가, RBAC 메뉴 키 `operation_status`(43개) |
| [v1.18.0](release/v1.18.0/RELEASE_NOTES.md) | 대시보드 **ISMS-P 이행률 한 화면 재구성** — 요약 1줄(게이지·상태 구성 막대·상태별 건수)과 도메인 3열(인증기준 3개 섹션별 묶음·섹션 이행률)로 재배치해 21개 도메인을 스크롤 없이 표시, **도메인별 상태 구성 막대·상태별 건수**(준수·부분준수·미준수·증적미제출·해당없음)로 미달 사유까지 색 구분, 이행률 기준 `준수 ÷ (전체 − 해당없음)` 명시·평가대상 0이면 `—`, 도메인 클릭 시 증적관리로 이동(`/isms?domain=`). **권한관리 기본 역할 권한**(ADMIN·MANAGER·USER)의 현재 권한 표시·수정 신설 — MANAGER·USER 편집 가능(ADMIN은 고정), 커스텀 Role과 **OR 합산**, 메뉴 표에 전체 선택/해제 추가, `custom_roles.builtin_role` 컬럼(ddl-auto)과 seed-when-empty 초기화로 **기존 화면 동작 유지**(MANAGER 전 메뉴 R/W/D 시드), `GET/PUT /api/admin/roles/builtin*` 추가. 권한 대상 메뉴에 SAST·모의훈련 보강(42개). **문서 제품명 `SecPortal` → `KSecPortal` 통일**(md 16개·51곳, 클래스명·패키지·컨테이너명·계정은 유지)과 알림 제목 접두어 `[SecPortal]` → `[KSecPortal]` 변경 |
| [v1.17.0](release/v1.17.0/RELEASE_NOTES.md) | **보안성 심의** 신설(보안 운영) — 신규 구축·변경 시스템의 설계 보안 검토를 요청→검토→결과(승인/조건부/반려)로 관리, 기본 체크리스트 20항목 자동 생성·항목별 적합/부적합 판정·미검토 시 결과 등록 차단, 신규 테이블 `security_reviews`/`security_review_items`(ddl-auto). **개인정보 현황보고서 그래프 시각화**(조치필요 배너·이행률 미터·누적 막대·순위 막대·표 보기, PDF도 화면과 동일 구성+상세수치 부록). **SAST 지적 조치**(CWE-89 식별자 검증·CWE-611 XXE 하드닝·CWE-330 CSPRNG 도입, 오탐 억제 주석 `sast:ignore` 지원)와 **SAST PDF 보고서·CWE 설명 팝업**. 취약점 **CVE 설명 팝업**(NVD), 보안문서 **파일 미리보기**(PDF·이미지·엑셀/CSV·텍스트), 정책 **다중 선택 삭제**(ADMIN), 교육 **검색 필터**, RSS 뉴스 태그·중복 요약 정리, 문서관리 → **보안 가이드 및 자료** 명칭 변경, 보안솔루션 연동 개발 가이드 문서 추가. nginx CSP에 `frame-src/object-src 'self' blob:` 추가(미리보기용) |
| [v1.16.0](release/v1.16.0/RELEASE_NOTES.md) | ISMS-P 증적관리 **전년도 증적 가져오기**(증적제목·내용·준수상태·첨부파일 실물 복제 + 연도별 현재상태·의견, 이미 증적이 있는 항목은 건너뜀)와 **가져오기 초기화**(가져온 레코드만 삭제·직접 등록분 보존, 참조 증적 동반 정리) 신규 — `isms_evidences/isms_item_notes.copied_from_year` 컬럼(ddl-auto 자동 반영), `GET/POST/DELETE /api/isms/copy-previous*` 추가. **코드관리 ISMS-P 101항목 탭**(항목별 기본 증적제목·증적내용·이행가이드 편집, 일괄등록 템플릿 기본값·이행가이드 열 반영, 101항목 기본 문안 시드 및 빈 값 백필). **모바일 화면 대응**(사이드바 오버레이·헤더 여백 축소·목록 테이블 25종 가로 스크롤). 취약점 **댓글 수정·삭제**(작성자 본인, `vulnerability_comments.updated_at`), 자산 목록 **자산유형(assetCategory) 필터·컬럼** |
| [v1.15.0](release/v1.15.0/RELEASE_NOTES.md) | 설정관리>업종설정 **법령·고시 검색 추가** — 기본 목록에 없는 법령을 국가법령정보센터(law.go.kr) 실시간 검색(법령+행정규칙 고시)으로 찾아 업종에 직접 추가·자동 선택, 추가 법령은 삭제 가능. 추가 법령은 앱 설정 `company.customLaws`에 업종별 저장되어 **법령준수관리·법령검토**(실시간 조문 조회)에 그대로 반영. `legalApiService.searchLaws()` 신규, 업종설정·법령준수관리가 정적 법령+추가 법령을 병합 렌더링. 프론트엔드 전용(백엔드 법령 프록시·앱 설정 API 재사용, DB·API 스키마 무관) |
| [v1.14.1](release/v1.14.1/RELEASE_NOTES.md) | 법령준수관리>법령검토 **업종 공통 법령 조문 조회 실패 수정** — 실시간(law.go.kr) 조회 실패 시 쓰는 내장 조문 폴백이 v1.14.0 신규 공통 법령에 누락돼 조문이 비어 보이던 문제를, 정보통신망법 3종·ISMS-P 고시·정보보호조치 지침·개인정보 영향평가 고시·AI 기본법 2종 8개 법령의 폴백 조문(`legalArticles.js`)을 추가해 해결. **폐지된 개인정보 보호법 시행규칙**은 현행 조회 불가라 업종 공통에서 제외. 프론트엔드 정적 데이터만 변경(DB·API 무관) |
| [v1.14.0](release/v1.14.0/RELEASE_NOTES.md) | 설정관리>업종설정 **"업종 공통" 카테고리 신설** — 업종과 무관하게 모든 일반법인이 적용받는 **개인정보 보호법 관련 법령·고시**와 **정보통신망법 관련 법령·고시**를 `일반법인(전 업종 공통)` 항목으로 일원화(업종설정·법령준수관리 양쪽 자동 반영), 기존 각 업종에 중복 등록돼 있던 개인정보 보호법 계열을 공통으로 이동하고 업종에서는 제거해 업종별 고유 법령만 유지, **AI 서비스 사업자**에 **AI 기본법**(인공지능 발전과 신뢰 기반 조성 등에 관한 기본법)·시행령 추가. **자산관리 "담당자" → "책임자"** 명칭 변경(목록·상세·등록, 운영담당자는 유지). 프론트엔드 데이터·라벨 변경으로 DB·API 영향 없음 |
| [v1.13.0](release/v1.13.0/RELEASE_NOTES.md) | ISMS-P 증적관리 **통제항목 팝업 전환**(목록 유지·증적 변경 시 건수/상태 즉시 갱신·팝업 연도와 목록 연도 동기화, `/isms/{id}` 라우트는 하위호환 유지), **항목별 의견·현재 상태 설명·이행 가이드** 신설(가이드는 항목 단위로 연도 무관, 의견·현재상태는 항목+연도 단위 1건, 작성자·수정일 기록), 증적 본문을 `IsmsEvidencePanel` 공용 컴포넌트로 추출해 팝업·상세 페이지가 공유(중복 ~500줄 방지), 신규 테이블 `isms_item_notes`·`isms_items.guide` 컬럼(ddl-auto 자동 반영), `GET/PUT /api/isms/items/{id}/note`·`PATCH /api/isms/items/{id}/guide` 추가 |
| [v1.12.1](release/v1.12.1/RELEASE_NOTES.md) | 보안 문서(정책) **마크다운 편집기** — 툴바(제목·굵게·기울임·목록·번호·인용·링크·코드·표·구분선, 선택영역 적용/미선택 시 예시 삽입 후 선택), **편집/미리보기 탭**, Tab 들여쓰기. **버그픽스**: 정책 본문이 `prose` 클래스에 스타일을 의존했으나 `@tailwindcss/typography` 미설치로 무효과 + Tailwind preflight 초기화가 겹쳐 제목·글머리표·표 테두리 없이 평문으로 표시되던 문제를 공용 `MarkdownView` 컴포넌트(도움말 뷰어와 동일 스타일, 신규 의존성 없음)로 해결, 미리보기 상태에서 내용 없이 저장되던 검증 누락 수정. 렌더링 `breaks: true` 적용(엔터=줄바꿈, 기존 정책 표시가 달라질 수 있음·저장 내용은 불변) |
| [v1.12.0](release/v1.12.0/RELEASE_NOTES.md) | 개인정보 영향평가(DPIA) **보고서 첨부파일** — 평가 1건에 구분별(결과보고서·개선이행·체크리스트·기타) **다중 첨부**, 문서 제목 지정(미입력 시 파일명), 다운로드·개별 삭제, 목록 **첨부 건수** 컬럼(집계 쿼리 1회), 평가 삭제 시 첨부 레코드·실제 파일 동반 삭제, 신규 테이블 `privacy_dpia_files`(ddl-auto 자동 생성·구분은 VARCHAR로 두어 마이그레이션 불요), `GET/POST /api/privacy/dpia/{id}/files`·`DELETE /api/privacy/dpia/files/{fileId}`·`GET /api/privacy/dpia/files/{fileId}/download` 추가, DPIA 응답에 `fileCount` 필드 추가 |
| [v1.11.1](release/v1.11.1/RELEASE_NOTES.md) | 대시보드 보안·법령 위젯 개선 — 취약점 정보 탭 분리(타이틀 **KRCERT 취약점정보**, 월 단위 조회기간 1주~12개월), 보안공지는 일 단위(1·3·7·14·30일) 유지, RSS 조회기간을 **서버 재조회**로 실제 반영(`GET /api/rss/krcert?days=`, 상한 90→366일)하는 버그픽스, 파비콘을 **설정관리 로고(login_logo)** 로 동적 적용(변경·삭제 즉시 반영) |
| [v1.11.0](release/v1.11.0/RELEASE_NOTES.md) | 설정관리>업종설정 **업종 내 개별 법령 선택**(부분 선택만 저장·법령준수관리/대시보드 반영), 개인정보 수집·이용 **동의서 버전 자동 관리**(버전 읽기전용·최초 1.0·이력 추가 시 자동증가·삭제 시 하위버전 롤백), 관리>메뉴관리 **상위 메뉴 추가·삭제·이름변경·하위 메뉴 상위 간 이동**(사이드바 즉시 반영·하위호환), 대시보드 보안·법령 위젯 **조회기간 선택**(법령 1주~12개월, RSS 1·3·7·14·30일 실제 날짜 필터)·**목록 스크롤**, 인프라 **MySQL 8.0→8.4 LTS 업그레이드**(인플레이스·볼륨 유지, 논리 덤프+볼륨 스냅샷 백업) |
| [v1.10.3](release/v1.10.3/RELEASE_NOTES.md) | 처리현황에서 제공 정보 직접 등록·수정(행 `제공` 버튼·흐름도 `제공 정보 관리`, 현재 처리업무 자동 연계, 국외이전 선택 시 이전 국가 필수, 처리업무 개인정보 항목 가져오기), 개인정보 현황보고서 한 화면 최적화(3열 그리드) 및 **PDF 다운로드**(`GET /api/reports/privacy/pdf`, 화면과 동일 집계 재사용·NanumGothic 임베딩), `GET /api/privacy/provisions?processingId=` 선택 필터 추가 |
| [v1.10.2](release/v1.10.2/RELEASE_NOTES.md) | 개인정보 처리현황 `처리시스템`을 자산관리 연계 콤보박스로 전환(자산유형 SERVICE + 유형 APPLICATION + 사용중 자산 목록에서 선택 또는 직접 입력, 자산명·담당부서 함께 표시), 파일관리 `운영 시스템`에도 동일 목록 적용(흐름 지도의 시스템명 일치 연결이 표기 불일치로 끊기는 것 예방). 스키마·API 변경 없음 |
| [v1.10.1](release/v1.10.1/RELEASE_NOTES.md) | 개인정보 흐름도 신설 — 업무별 흐름도(라이프사이클 해당 단계 강조, `업무흐름도` 텍스트를 `→`·줄바꿈 기준으로 단계 노드 분해, 나가는 제공처), 전체 흐름 지도(처리업무 → 시스템·개인정보파일 → 제공·국외이전; 파일은 시스템명 일치로, 제공처는 연계 처리업무 지정으로 연결), 미연결 개인정보파일·미연결 제공 누락 점검 섹션, 제공관리 `연계 처리업무` 선택 추가(`privacy_provisions.processing_id`, ddl-auto 자동 추가) |
| [v1.10.0](release/v1.10.0/RELEASE_NOTES.md) | 개인정보보호 메뉴 14개 재편(라이프사이클 순), 신규 11개 메뉴 — 처리현황·파일관리(민감정보/고유식별정보)·수집이용(동의서 버전관리·개정본)·제공관리(제3자/공동이용/국외이전)·보유기간(만료 D-day·자동알림)·파기관리(승인·증적·**보유기간 자동 전이**)·DPIA·유출관리(**신고기한 72h 자동산정**)·권리행사(**SLA 10일 자동산정**)·보호조치(7종)·현황보고서(9개 영역 집계), Spring Boot 3.3.5(EOL)→3.5.16·Spring Security 6.5.11·jasypt 4.0.4 보안 업그레이드, nginx 릴리즈 이미지 1.27→1.30-alpine, 환경설정 정보 탭 기술스택 실제 버전 자동 조회(`/api/system/version`) |
| [v1.9.0](release/v1.9.0/RELEASE_NOTES.md) | 대시보드 **법령 개정정보 위젯** 신설(KRCERT 위젯에 탭 추가·위젯명 "보안 · 법령 정보", 법제처 Open API 실시간 조회·법령구분 배지·소관부처/제개정구분/시행일/공포일 표시, 업종 설정 법령 기준·12시간 브라우저 캐시), 설정관리 **법령 개정정보 조회 기간**(프리셋 1주~12개월 또는 1~365일, 기본 30일), 수탁사 관리 **선택(일괄) 삭제**(화면에 보이는 항목만·점검 이력 동반 삭제 안내), 개인정보처리방침 일괄등록 **최근 URL 이력**, 보안이벤트 목록 상태별 건수 표시 오류 수정. 프론트엔드 전용(백엔드·DB 변경 없음) |
| [v1.8.0](release/v1.8.0/RELEASE_NOTES.md) | 개인정보처리방침 URL에서 수탁사·위탁업무·재수탁사 자동 추출·확인·수정 후 일괄등록(중복 자동 제외), 수탁사 재수탁사 항목 추가, 월간점검 이전 월 항목 복사, 피싱 발송 처리 결과 로그(성공/실패·사유), 메일서버(SMTP) 설정 화면(ADMIN·연결 테스트) |
| [v1.7.1](release/v1.7.1/RELEASE_NOTES.md) | 수탁사 점검 건별 이력 보관(연도·수탁사 유니크 제약 제거), 점검항목 기본 템플릿 코드관리 일원화·수탁사 점검항목 관리 메뉴 제거, 월간(32)·수탁사(20) 기본항목 시작 시 자동 시드 |
| [v1.7.0](release/v1.7.0/RELEASE_NOTES.md) | 자산 시점(스냅샷) 이력·자산유형별 현황, 위험 처리 계획(완료 차수 '감소' 항목 연동·차수 스냅샷), 등록/수정/상세 팝업 UX 전면 개편, 사용자 계정 잠금 관리, 위험평가 처리방법 '경감→감소'·일괄처리 4종·처리방법/취약점 필터 |
| [v1.6.0](release/v1.6.0/RELEASE_NOTES.md) | 소스 취약점 점검(SAST) — GitHub 의존성·코드·시크릿 알림 + 내장 OWASP 정적분석(소스코드 직접 점검), 설정관리 API 연동 |
| [v1.5.0](release/v1.5.0/RELEASE_NOTES.md) | 문제은행 분류별 현황·일괄 삭제, 일괄등록 동일 문제 자동 제외·등록 버튼 중복 클릭 방지, 문제은행 가져오기 선택 누락 버그 수정 |
| [v1.4.0](release/v1.4.0/RELEASE_NOTES.md) | 도움말 메뉴(웹 매뉴얼 뷰어), 사용자 추가 비밀번호 보기 토글, 매뉴얼 최신화·스크린샷 전면 갱신 |
| [v1.3.0](release/v1.3.0/RELEASE_NOTES.md) | SBOM CycloneDX 1.5 표준 전환 — JSON 내보내기/가져오기, type·group·PURL·SPDX 라이선스 |
| [v1.2.0](release/v1.2.0/RELEASE_NOTES.md) | SBOM 관리 — SW별 라이브러리 구성 관리, 엑셀 일괄등록, SW 자산 SBOM 맵핑 |
| [v1.1.0](release/v1.1.0/RELEASE_NOTES.md) | 문제은행, 퀴즈 한 문항씩 풀이·오답 리뷰, 교육·훈련 결과 화면 |
| [v1.0.0](release/v1.0.0/RELEASE_NOTES.md) | 최초 릴리즈 — 정보보호 포탈 전 기능 (아래 주요 기능 참조) |

---

## 관련 문서

| 문서 | 설명 |
|------|------|
| [INSTALL.md](INSTALL.md) | 최초 설치 단계별 가이드 |
| [docs/user-manual.md](docs/user-manual.md) | 사용자 매뉴얼 (앱 내 **도움말** 메뉴에서 보는 문서의 원본) |
| [docs/api.md](docs/api.md) | REST API 전체 명세 |
| [docs/architecture.md](docs/architecture.md) | 시스템 아키텍처 개요 |
| [docs/menu-list.md](docs/menu-list.md) | 전체 메뉴 구조 목록 |
| [docs/faq.md](docs/faq.md) | 자주 묻는 질문 |
| [docs/security-guide.md](docs/security-guide.md) | nginx·Spring Boot·Docker 보안 설정 상세 설명, HTTPS 적용 방법 |
| [docs/pi-db-encryption-impact.md](docs/pi-db-encryption-impact.md) | DB 개인정보 암호화 영향도 검토 (저장 컬럼 현황·방식별 영향·권장안) |
| [docs/security-solution-integration-guide.md](docs/security-solution-integration-guide.md) | 보안솔루션 연동 개발 가이드 |
| [docs/okta-integration.md](docs/okta-integration.md) | Okta SSO 연동 가이드 |
| [docs/slack-integration.md](docs/slack-integration.md) | Slack 알림 연동 가이드 |
| [docs/docker-setup.md](docs/docker-setup.md) | Docker 환경 구성 |
| [docs/development-setup.md](docs/development-setup.md) | 로컬 개발 환경 설정 |
| [docs/intellij-community-setup-guide.md](docs/intellij-community-setup-guide.md) | IntelliJ Community 개발 환경 설정 |
| [docs/aws-deployment.md](docs/aws-deployment.md) · [docs/ec2-deploy-setup.md](docs/ec2-deploy-setup.md) | AWS EC2 배포 가이드 |
| [docs/jmx-setup-guide.md](docs/jmx-setup-guide.md) | JMX 모니터링 활성화 방법 (로컬·운영 서버·SSH 터널·인증) |
| [docs/java-monitoring-setup-guide.md](docs/java-monitoring-setup-guide.md) | java-monitor 대시보드 연동 가이드 |

---

## 기여

PR과 이슈를 환영합니다.

1. `feature/기능명` 브랜치 생성
2. 구현 후 PR 요청
3. 리뷰 후 main 병합

---

## 라이선스

[MIT License](LICENSE) © 2025 Monosun — [한국어 번역본](LICENSE.ko.md)
