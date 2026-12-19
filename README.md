# 광전타임즈

편집자는 사진을 고르고 기사를 작성합니다. 독자는 섹션에서 기사를 찾거나 공유 링크로 본문에 바로 들어옵니다. 두 경로는 같은 기사 데이터를 서로 다른 화면으로 보여 줍니다.

[기사 작성](./app/admin/write) → [미디어 관리](./app/admin/media) → [독자용 지면](./app/%28main%29) → [공유 화면](./app/%28share%29)

## 로컬 개발

데이터를 읽고 쓰려면 별도의 개발용 Supabase 프로젝트가 필요합니다. 저장소 루트의 `.env.local`에 필요한 값을 설정하세요.

```dotenv
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
```

```sh
npm ci
npm run dev
```

## 브라우저 테스트

개발 서버와 테스트 데이터를 준비한 뒤 [시나리오](./e2e)를 확인하고 `npx playwright test`를 실행합니다.

## License

Copyright © 2026 광전타임즈 (KJTIMES). All rights reserved.
