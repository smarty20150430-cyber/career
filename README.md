# 커리어넷 기준 진로희망 작성 & 피드백

- `index.html` — 학생 작성 화면 + 관리자 화면 (한 페이지)
- `api/feedback.js` — Vercel 서버 함수. Gemini로 AI 피드백 생성 (API 키는 서버에만 보관)
- 제출 기록 — Supabase DB `career_submissions` 테이블 (직접 조회 불가, 함수로만 접근)

## Vercel 환경변수
| 이름 | 설명 |
|---|---|
| `GEMINI_API_KEY` | Google AI Studio에서 발급한 키. 없으면 규칙 기반 피드백으로 동작 |
| `GEMINI_MODEL` | (선택) 기본값 `gemini-3-flash-preview` |

## 관리자 비밀번호
비밀번호는 코드가 아니라 DB(`career_admin`)에 암호화되어 저장됩니다. 5번 틀리면 5분간 잠깁니다.
변경: Supabase SQL Editor에서
```sql
update public.career_admin set pin_hash = extensions.crypt('새비밀번호', extensions.gen_salt('bf')) where id = 1;
```
