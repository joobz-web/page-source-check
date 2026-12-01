# page-source-check

AI 코딩 에이전트(Claude Code, Codex)용 웹사이트 점검 스킬. AI로 만든 홈페이지에서 자주 나는 보안·개인정보 실수를 주소 하나(또는 프로젝트 폴더)로 찾고, 코드에서 고칠 수 있는 것은 고치고, 계정에서 할 일은 순서로 안내합니다.

```
이 웹사이트 점검해줘 https://example.com
```

## 점검 범위

| 영역 | 항목 |
|---|---|
| 정보 노출 | HTML·CSS·JS 주석 속 작업 메모, 코드에 직접 들어간 개인정보(휴대폰·주민번호·개인 메일), 내부 경로·스테이징 주소, 공개된 소스맵과 그 안의 원본 코드(`sourcesContent`) |
| 비밀키 노출 | OpenAI·Anthropic·Stripe·AWS·GitHub·Slack·메일 발송(SendGrid·Resend·Brevo·Mailgun) 키 형식, Supabase 키의 역할 판별(JWT 해독으로 공개용 `anon`과 관리자용 `service_role` 구분), `sb_secret_` |
| 전송 구간 보안 | HTTPS 적용, HTTP→HTTPS 자동 전환, 혼합 콘텐츠 |
| 보안 헤더 | HSTS, CSP, X-Content-Type-Options, Referrer-Policy, 클릭재킹 방지(X-Frame-Options·`frame-ancestors`), 세션 쿠키 속성(`Secure`·`HttpOnly`·`SameSite`) |
| 취약 라이브러리 | 알려진 취약점이 있는 버전의 jQuery(<3.5), Bootstrap(<3.4.1), AngularJS 1.x, Lodash(<4.17.21) |
| 개인정보보호법 준수 | 연락처 수집 폼의 수집·이용 동의 고지(제15조), 개인정보 처리방침 게시(제30조), 처리방침에 빠진 외부 추적 서비스(위탁·국외 이전) |
| 로그·출력 | 화면 코드의 `console` 출력에 담긴 입력값·개인정보, 오류 수집·세션 녹화 도구(Sentry, LogRocket, Hotjar, Clarity 등) 사용 |
| AI·비용 | 브라우저에서 AI API(OpenAI, Anthropic, Gemini 등) 직접 호출, 공개용 환경 변수(`VITE_`, `NEXT_PUBLIC_` 등)에 든 비밀값 |
| 관리자·명단 | 관리자 로그인 아이디·비밀번호가 화면 코드에 글자로 박혔는지(압축된 코드 포함), 그런 화면이 공개 키로 명단을 불러오는지(로그인 없이 명단을 읽게 짜인 구조), 고객 표를 불러와 console에 찍는 코드, 비밀번호 확인을 브라우저에서 하는지, 신청·문의 명단을 화면 코드에서 공개 키로 불러오는지(로그인 뒤·RLS 확인 필요) |
| 봇·자동 공격 | 상담·신청 폼에 봇 막는 장치(함정 칸·캡차·Turnstile)가 있는지, 신청을 브라우저에서 DB로 바로 저장해 봇이 무제한 넣을 수 있는지, 신청마다 문자·알림톡·메일을 보내는 기능을 화면 코드가 바로 부르는지(문자 폭탄·요금), 폴더가 있으면 신청 처리 코드의 봇 확인·반복 횟수 제한 |
| 공개 파일·응답 | robots.txt의 관리자 경로, 링크·사이트맵의 테스트·관리용 페이지, CORS 전체 허용, 오류 화면의 서버 경로·스택 노출 |
| `--own` (자기 소유 사이트 한정) | 숨은 파일 노출(`.env`·`.git`·DB 백업 등, 내용 표식으로 판별), 잊은 관리·테스트 경로, API 문서·디버그 화면, 디렉터리 목록, 공개 키로 Supabase 테이블 조회(RLS), Supabase·Firebase Storage 목록, Firebase 실시간 DB |
| 프로젝트 폴더 | `.env` 깃 추적·커밋 이력·`.gitignore`, 마이그레이션의 RLS 미적용 테이블·`using (true)` 정책·`grant ... on all tables ... to anon`·공개 버킷, Firebase 규칙 `if true`, Stripe 웹훅 서명 검증 누락, 클라이언트 금액 신뢰, AI·문자·메일 호출의 사용량 제한, 서버 함수의 요청 본문 로깅 |

단일 페이지 앱과 AI 빌더(Lovable, Bolt, v0)로 만든 사이트는 내용이 JS에 있어서, HTML 외에 같은 사이트의 JS 묶음 파일까지 수집합니다(페이지 20, 파일 40).

## 출력

- 심각도(높음/중간/확인/낮음)별 점검 결과 표: 위치(파일:줄), 가린 증거, 영향
- 조치 주체 구분: 에이전트가 코드 수정 / 사용자가 관리 화면에서 조치(키 교체, RLS, Firebase 규칙)
- 수정 요청 시: 원본 백업 → src 수정 → 재스캔 0건 확인 → 시각적 회귀 확인. 배포는 하지 않음

## 설치

```
이 저장소의 skills/page-source-check 폴더를 ~/.claude/skills/ 에 설치해 줘: https://github.com/joobz-web/page-source-check
```
Codex는 `~/.codex/skills/`(또는 프로젝트 `.agents/skills/`)에 같은 폴더를 둡니다. 의존성: Python 3 표준 라이브러리.

직접 실행: `python3 skills/page-source-check/scripts/scan.py <url|dir> [--own]` (윈도우는 `python` 또는 `py`)

계정 안에서만 할 수 있는 조치(AI 대화 공유 링크, API 사용 한도, Supabase 화면 설정, 호스팅 로그, 드라이브 공유)는 `references/account-checklist.md`에 순서로 정리했습니다.

## 사용자 입력이 필요할 때

URL만으로 고칠 수 없는 것(배포 설정 netlify.toml·vercel.json, 리다이렉트, 넷리파이 폼 재감지 등)은 추측해서 재구성하지 않고, 필요한 파일이나 프로젝트 폴더를 사용자에게 콕 집어 요청한 뒤 거기서 고칩니다. 못 받으면 점검 결과와 "직접 하셔야 하는 일"만 안내하고, 설정 파일을 임의로 다시 만들어 배포하지 않습니다(리다이렉트·헤더가 날아갈 위험).

## 한계

로그인 이후 화면, 다른 사용자 데이터 접근(IDOR) 같은 실제 권한 우회, Supabase·Firebase 외 백엔드, 남의 사이트 DB 권한은 보지 않습니다. DB는 읽기만 시험하고 쓰기·반복 호출 시험은 하지 않습니다. 폴더 점검의 '(확인 필요)' 항목은 코드 패턴으로 짐작한 결과입니다. 침투 테스트와 법률 검토를 대체하지 않습니다.

## 사용 원칙

타인 사이트는 공개 응답만 수집합니다. `--own`과 수정 기능은 소유했거나 점검 권한을 받은 사이트에만 쓰세요.

## 참고한 프로젝트

점검 항목을 정할 때 아래 공개 프로젝트를 참고했습니다(코드는 새로 작성).
- [raroque/vibe-security-skill](https://github.com/raroque/vibe-security-skill) (MIT): 공개용 환경 변수 접두어, RLS `using (true)`·Storage, 결제 웹훅, AI 사용 한도
- [benavlabs/vibe-check](https://github.com/benavlabs/vibe-check) (MIT): 내용 표식으로 숨은 파일 판별, 디버그·API 문서 경로, CORS, 오류 화면
- [globalmpc/vibe-preflight](https://github.com/globalmpc/vibe-preflight) (MIT): 비용·남용(사용량 제한) 관점
- [Perufitlife/supabase-security-skill](https://github.com/Perufitlife/supabase-security-skill): `grant ... to anon` 일괄 권한 문제

---
MIT · 이효율 (Threads @leehyoyoul)
