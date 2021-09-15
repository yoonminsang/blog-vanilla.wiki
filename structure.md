```
🔥 server🔥
├── src
│ ├─config (설정 파일)
│ ├─loaders (서버 시작할때 기본 설정 불러오기)
│ ├─middlewares (미들웨어)
│ ├─routes (라우트)
│ ├─controllers (컨트롤러)
│ ├─services (데이터 가공, 비지니스 로직 처리)
│ ├─repositories (쿼리문 / dao)
│ ├─models (모델 / dto)
│ ├─validation (req 값 검증, 미들웨어 역할)
│ ├─types (ts 공통 타입, 인터페이스)
│ ├─utils (유틸 함수)
│ ├─error (에러 처리)
├─app.ts(엔트리 포인트)
├─package.json
├─tsconfig.json
├─.eslintrc.json
├─.prettierrc
└─.env
```