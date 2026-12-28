# 로스트아크 정보 웹

로스트아크 캐릭터, 길드, 경매장, 거래소, 콘텐츠와 뉴스를 둘러보는 Next.js 앱입니다. 페이지는 App Router의 [app/](app/)에서 관리합니다.

## 로컬 실행

Node.js 22.13 이상인 22.x 또는 Node.js 24 이상이 필요합니다.

```sh
npm ci
npm run dev
```

브라우저에서 [http://localhost:3000](http://localhost:3000)을 엽니다.

## 검사

```sh
npm run lint
npm run build
npx playwright install chromium
npm test
```

[라우트 테스트](tests/routes.spec.mjs)에서 주요 화면의 이동과 렌더링을 확인합니다.
