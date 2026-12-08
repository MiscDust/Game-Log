# GameLog

게임 라이브러리와 플레이 기록을 관리하는 웹 애플리케이션.

Node.js · Express 5 · EJS · MongoDB(Mongoose) · Vercel

## 실행

Node.js 26.x와 MongoDB(로컬 또는 Atlas)가 필요하다.

```bash
npm ci
cp .env.example .env
```

Windows PowerShell에서는 파일을 복사할 때 `Copy-Item .env.example .env`를 사용한다.

`.env`에 `MONGODB_URI`와 `SESSION_SECRET`을 설정한 뒤 `npm run dev`로 실행한다. 기본 접속 주소는 `http://localhost:3000`이다. IGDB 검색에는 `TWITCH_CLIENT_ID`와 `TWITCH_CLIENT_SECRET`이, Steam API 호출에는 `STEAM_API_KEY`가 필요하다.

| 명령 | 하는 일 |
|---|---|
| `npm run dev` | 개발 서버 (nodemon) |
| `npm start` | 일반 실행 |
| `npm test` | `tests/`의 테스트 실행 (`node --test`) |

## 폴더

```
app.js          Express 앱 구성. Vercel 진입점
bin/www         로컬 실행용. 포트를 연다
config/         환경 변수, DB, 세션, 상수
models/         Mongoose 모델
routes/         URL → 컨트롤러 연결
controllers/    요청 처리, 화면 렌더링
services/       IGDB·Steam 연동, 여러 모델에 걸친 로직
middleware/     로그인·소유권 확인, 에러 처리
views/          EJS 화면 (partials/ 와 기능별 폴더)
public/         정적 파일 (CSS, 브라우저 JS, 이미지)
tests/          단위 테스트
```

## 협업

- `main`에 직접 커밋하지 않는다. 이슈 → `종류/번호-내용` 브랜치 → PR → Squash and merge.
- 커밋 메시지: `종류: 무엇을 했는지 (#이슈번호)` (종류: `feat`, `fix`, `style`, `refactor`, `docs`, `test`, `chore`)
- `.env`와 API 키는 저장소, 이슈, PR 어디에도 올리지 않는다.
