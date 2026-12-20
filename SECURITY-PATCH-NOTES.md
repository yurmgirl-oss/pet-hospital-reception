# 23si.net 보안 패치 적용 안내

## 이번 패치에서 변경한 내용
- `/api/receptions`의 전체 접수 조회(GET), 상태 변경(PATCH), 목록 숨김(DELETE)에 `X-Clinic-Pin` 검증을 추가했습니다.
- 공개 접수 등록(POST)은 보호자 접수 흐름을 위해 공개 상태로 유지했습니다.
- 접수 전체 조회는 관리자 PIN 인증을 요구하도록 변경했습니다. 접수 현황판과 내부 대기화면도 PIN 입력 후 조회됩니다.
- `/api/m8-management` 전체 메서드에 관리자 PIN 검증을 추가했습니다.
- `/api/focus-management` PIN 비교를 개선했습니다(기존 인증 유지).
- 직원용 페이지(counter, m6, m8, m5-admin)에 탭 단위 PIN 입력 도우미를 추가했습니다.
- Pages 공통 보안 헤더 미들웨어를 추가했습니다.
- 직원용 HTML에 검색엔진 비색인 메타 태그를 추가했습니다.

## 배포 전 필수 확인
1. Cloudflare Pages 프로젝트의 Environment Variables / Secrets에 `COUNTER_PIN`이 설정되어 있는지 확인하세요.
2. PIN은 최소 12자 이상의 추측하기 어려운 값으로 교체하세요. 기존 PIN을 다른 서비스와 공유하지 마세요.
3. Preview와 Production 환경 모두에 Secret이 설정되어 있는지 확인하세요.
4. 배포 후 직원용 페이지에서 PIN 입력 후 접수목록 조회, 상태변경, 목록숨김, M8 조회/등록/수정/삭제를 각각 시험하세요.
5. 보호자 초진/재진 접수 POST, 카카오 알림, 이메일 알림이 정상인지 시험하세요.
6. PIN 없이 `/api/receptions`에 접속했을 때 401이 반환되는지 확인하세요.

## 중요한 한계와 추가 조치
- URL 이름을 어렵게 바꾸는 것은 인증을 대신하지 않습니다. 이번 패치는 기존 HTML 경로를 바꾸지 않았습니다. 파일 이동은 내부 링크와 외부 즐겨찾기를 깨뜨릴 수 있어 별도 단계로 진행해야 합니다.
- PIN은 브라우저에서 입력되어 요청 헤더로 전송됩니다. 직원용 관리자 접근을 더 강하게 보호하려면 Cloudflare Access를 관리자 경로와 관리자 API에 적용하는 것이 권장됩니다.
- `medication-plans`의 보호자 조회는 출력번호+전화번호 뒤 4자리와 IP 기반 제한을 사용합니다. PIN 없이 공개되어야 하는 보호자 기능이므로 별도 위협모델 검토가 필요합니다.
- `notice`의 공개 GET은 대기화면 공지 표시를 위해 유지했고, POST는 기존 PIN 검증을 유지했습니다.
- 별도 Worker 도메인(`m5-api.yurmgirl.workers.dev`)은 이 저장소 코드 범위 밖이므로 해당 Worker도 별도 점검이 필요합니다.
- `reception-images.js`는 기존 `X-Counter-Pin` 인증을 유지합니다. 현재 counter 화면의 이미지 저장/검색 PIN 흐름은 그대로 두었습니다.
- 이 ZIP은 코드 패치이며 Cloudflare에 자동 배포되지 않습니다. 배포 전 반드시 Preview 환경에서 테스트하세요.
