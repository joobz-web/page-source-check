# 수정 가이드

점검 결과의 항목별로 어떻게 고치는지 적었다. 스킬이 직접 고치는 것과 사람이 콘솔에서 해야 하는 것을 나눈다.

## A. 에이전트가 코드에서 고치는 것 (요청 시에만)

| 항목 | 조치 |
|---|---|
| 작업 메모 주석 | 원본 코드(src)에서 주석 삭제. 문자열 안 `//`(예: `https://`)는 건드리지 않는다 |
| 테스트 고객 데이터·주석 속 번호 | 삭제 |
| 소스맵 공개 | Vite `build.sourcemap: false` / Next.js `productionBrowserSourceMaps: false` / CRA `GENERATE_SOURCEMAP=false` |
| 화면 코드 속 비밀키 | 코드에서 빼고 서버 환경 변수로. 화면 코드에서 서버 키를 쓰던 호출은 서버 함수(Edge Function 등)로 옮기는 안을 사용자에게 보여 주고 확인받는다 |
| 보안 헤더 없음 | 아래 B의 호스팅별 설정 파일을 만든다 |
| 폼 동의 문구 없음 | 아래 C의 문구와 체크박스를 제출 버튼 위에 넣고, 체크 안 하면 제출 안 되게 한다 |
| 처리방침 링크 없음 | 푸터에 `/privacy` 링크를 넣고, 내용 초안을 만든다(최종은 사용자 확인) |
| 오래된 라이브러리 | 최신 버전으로 올리고 화면이 그대로인지 확인 |
| HTTP 혼합 콘텐츠 | `http://` 주소를 `https://`로 |
| robots.txt의 관리자 주소 | 줄 삭제. 관리자 페이지는 로그인으로 막는다 |
| 확인용 출력에 입력값 | 화면 코드의 `console.log(...)` 중 입력값·이메일·연락처를 찍는 줄 삭제. 빌드 설정에서 운영 빌드의 console 출력을 빼는 방법(Vite `esbuild.drop: ['console']`)도 제안 |
| 서버 로그에 요청 통째 기록 | 서버 함수의 `console.log(body)` 류를 지우거나 개인정보를 뺀 값만 남긴다(예: `console.log("문의 접수", { id })`). 이미 쌓인 로그는 호스팅에서 보관 기간이 지나면 지워진다고 안내 |
| 브라우저에서 AI API 직접 호출 | AI 호출을 서버 함수(Netlify Functions, Vercel API, Supabase Edge Function)로 옮기는 안을 보여 주고 확인받아 옮긴다. 키는 서버 환경 변수로. 옮긴 뒤 키 새로 발급 안내 |
| 공개용 변수에 비밀값 | `VITE_`·`NEXT_PUBLIC_` 같은 접두어를 뗀 서버 변수로 바꾸고, 그 값을 쓰던 화면 코드는 서버 함수로 옮긴다. 키 새로 발급 안내 |
| 키 파일이 깃에 올라감 | `.gitignore`에 `.env`, `.env.*` 추가 → `git rm --cached .env`. 예전 커밋에 남은 키는 지울 수 없다고 보고 새로 발급하게 안내(기록 다시 쓰기는 사용자가 원할 때만) |
| 잠금(RLS) 없이 만든 표 | 새 마이그레이션 파일로 `alter table ... enable row level security;`와 필요한 정책만 추가. 기존 파일은 고치지 않는다. 실행은 사용자가 |
| '전부 허용' 규칙, 모든 표 열어 줌 | 필요한 표·동작만 허용하는 정책·권한으로 바꾸는 마이그레이션 초안. 실행은 사용자가 |
| 결제 알림 확인 없음 | Stripe `stripe.webhooks.constructEvent(본문, 서명 헤더, 웹훅 비밀키)`로 확인한 뒤에만 주문 처리 |
| 화면에서 보낸 금액으로 결제 | 서버에서 상품 번호로 가격을 찾아 쓰도록 바꾼다 |
| 사용량 제한 없음 | 방문자(IP)·회원별 하루 횟수 제한 코드 초안. 저장소가 없으면 호스팅 기본 기능(Netlify·Vercel 방화벽 규칙)을 안내. AI 회사 월 한도 설정은 account-checklist.md 3절 |
| 관리·테스트 주소가 열림 | 다 쓴 페이지면 삭제. 쓰는 페이지면 로그인 뒤에 두고, 당장은 호스팅의 비밀번호 보호나 `noindex`로 막는 안 |
| 폴더 목록이 열림 | 호스팅 설정에서 폴더 목록 보기 끄기, 폴더에 빈 `index.html` 두기 |

## B. 보안 헤더 (호스팅별)

Netlify `netlify.toml`:
```toml
[[headers]]
  for = "/*"
  [headers.values]
    Strict-Transport-Security = "max-age=31536000; includeSubDomains"
    X-Content-Type-Options = "nosniff"
    Referrer-Policy = "strict-origin-when-cross-origin"
    X-Frame-Options = "DENY"
    Content-Security-Policy = "frame-ancestors 'none'"
```

Vercel `vercel.json`:
```json
{ "headers": [{ "source": "/(.*)", "headers": [
  { "key": "Strict-Transport-Security", "value": "max-age=31536000; includeSubDomains" },
  { "key": "X-Content-Type-Options", "value": "nosniff" },
  { "key": "Referrer-Policy", "value": "strict-origin-when-cross-origin" },
  { "key": "X-Frame-Options", "value": "DENY" },
  { "key": "Content-Security-Policy", "value": "frame-ancestors 'none'" }
]}]}
```

Cloudflare Pages·Netlify `_headers`:
```
/*
  Strict-Transport-Security: max-age=31536000; includeSubDomains
  X-Content-Type-Options: nosniff
  Referrer-Policy: strict-origin-when-cross-origin
  X-Frame-Options: DENY
```

CSP는 `frame-ancestors`만 먼저 넣는다. `script-src`까지 넣으면 분석 도구·채팅 위젯이 막힐 수 있으니, 쓰는 외부 서비스 목록(점검 결과의 '외부 서비스')을 보고 사용자와 함께 정한다.

## C. 수집·이용 동의 고지 (개인정보보호법 제15조)

```
[필수] 개인정보 수집·이용 동의
- 수집 항목: [이름, 연락처, 문의 내용]
- 이용 목적: [상담 신청 확인과 회신]
- 보유 기간: [상담 종료 후 1년, 이후 바로 파기]
- 동의를 거부할 수 있으며, 거부하면 상담 신청이 어렵습니다.
□ 위 내용에 동의합니다
```
마케팅 문자·메일을 보낼 거면 [선택] 마케팅 수신 동의를 따로 받는다. 최종 문구는 법률 검토를 권한다.

## D. 사이트 운영자가 관리 화면에서 할 일

| 항목 | 관리 화면 | 절차 |
|---|---|---|
| Supabase 표가 로그인 없이 읽힘 | Supabase 대시보드 | Advisors → Security Advisor에서 'RLS Disabled in Public' 확인 → Database → Policies → 그 표의 Enable RLS → 확인 창 Enable RLS. 켜면 정책이 없는 표는 아무도 못 읽고 못 쓴다. 문의 폼이 저장돼야 하면 아래 SQL로 '저장만 허용' 정책을 만든다 |
| Firebase DB가 열려 있음 | Firebase 콘솔 → Realtime Database → 규칙 | `".read": "auth != null"` 이상으로 바꾸고 게시 |
| 비밀키 노출 | 키를 발급한 곳(OpenAI, Supabase 등) | 새 키 발급 → 사이트에 넣기 → 확인 → 옛 키 삭제. 모르는 사용 기록이 있으면 옛 키부터 바로 삭제 |
| HTTPS 강제 이동 | 호스팅 설정 | Netlify: Domain management → HTTPS / Vercel: 기본 적용 / 카페24·아임웹: 보안서버(SSL) 설정 |
| 관리자 비밀번호 기본값 | 관리자 페이지 | 바로 변경, 2단계 인증 켜기 |
| 파일 저장소 공개 | Supabase → Storage / Firebase → Storage → 규칙 | 고객 파일 버킷은 Public 끄기, 로그인한 본인 폴더만 읽게 정책·규칙 변경 |
| 오류 수집·화면 녹화 도구 | 그 도구 관리 화면 | 입력칸 가리기(마스킹) 켜기, 처리방침에 업체명 추가 |

계정에서만 할 수 있는 나머지(AI 공유 링크, 키 사용 한도, 드라이브 공유, 호스팅 로그 확인)는 `account-checklist.md`를 따른다.

문의 폼용 Supabase 정책(저장만 허용, 읽기는 막음):
```sql
alter table public.<표 이름> enable row level security;
create policy "누구나 문의 저장만" on public.<표 이름>
  for insert to anon with check (true);
```
읽기는 대시보드나 서버(서비스 키)로만 한다.

## E. 상담·신청 폼 봇 방어(캡차·허니팟) 넣기

폼에 봇 막는 장치가 없다고 나오면, 한 가지를 바로 코드에 박지 말고 **방식을 사용자에게 물어 고른 뒤 필요한 계정·키를 받아서** 넣는다. 방식마다 사용자가 해줄 일과 방문자 경험이 다르다. 폼이 올라간 곳(넷리파이·버셀·직접 서버)과 원하는 경험(클릭 없음 vs 허용)에 맞춰 아래를 객관식으로, 각 항목에 '사용자가 해줄 일'과 추천을 붙여 묻는다.

| 방식 | 방문자 | 사용자가 해줄 일 | 비고 |
|---|---|---|---|
| 허니팟(숨은 칸) | 불편 없음 | 없음 | 가장 가벼운 1차 방어. 캡차와 같이 쓰면 더 튼튼 |
| 넷리파이 기본 reCAPTCHA | '로봇 아님' 클릭 | 없음(계정·키 불필요) | 넷리파이 폼이면 가장 빠름. 클릭이 전환을 떨어뜨릴 수 있음 |
| Cloudflare Turnstile | 클릭 없음 | Cloudflare 계정에서 위젯 만들어 사이트키·시크릿키 전달(없으면 무료 가입) | 검증용 서버 함수 하나 필요 |
| Google reCAPTCHA v2/v3 | v2 클릭 / v3 없음 | Google reCAPTCHA에서 사이트키·시크릿키 전달 | v3는 서버 검증 필요 |
| hCaptcha | 설정따라 클릭/없음 | hCaptcha 계정에서 키 전달 | Turnstile과 비슷 |

- 신청이 적거나 전환이 중요한 사이트면 방문자 클릭이 없는 쪽(허니팟+Turnstile 또는 v3)을 먼저 권한다. 클릭 한 번이 진짜 문의를 떨어뜨릴 수 있다.
- 키는 사용자가 발급해 주는 것만 넣고 지어내지 않는다. **시크릿키는 화면 코드에 넣지 말고 서버 함수·환경변수에만** 둔다.
- 고른 방식에 맞게 폼 HTML(위젯·필수 속성)과 필요하면 제출 검증 서버 함수를 넣는다. 이미 허니팟이 있으면 그대로 두고 함께 쓴다.
- **넷리파이 폼은 위젯·칸을 더하면 폼을 다시 감지시켜야 반영된다**: 넷리파이에서 그 폼을 지우고 사이트를 다시 배포하면 새로 감지된다. 이 순서를 안내한다.

## F. 검증

1. 빌드 결과 폴더를 `scan.py <폴더>`로 다시 점검해 0개인지 본다.
2. 배포 뒤 `scan.py <주소> --own`으로 다시 점검한다.
3. 고치기 전후 화면을 스크린샷으로 비교한다.
