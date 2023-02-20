## MSW (Mock Service Worker) 라이브러리
- **기능**
   - 백엔드 API 모킹
   - 테스트용 API 서버

---
- **설치순서**
1. yarn add msw --dev
2. npx msw init public/ --save
---
3. mkdir src/mocks
4. mkdir src/mocks/api
5. mkdir src/mocks/api/data
6. touch src/mocks/workers.ts
7. touch src/mocks/api/data/testData.ts (이름자유)
4. touch src/mocks/handlers.ts

<img width="200px" alt="msw-1" src="https://user-images.githubusercontent.com/96574345/220067780-cf25f9b7-796b-491e-91f6-8ce1f0b042ea.png">

- **여기부터 무조건 적어줘야 하는 코드 셋팅**<br>
**/src/mocks/worker.ts**
```javascript
import { setupWorker } from "msw";
import handlers from "./api/handlers";

export const worker = setupWorker(...handlers);
```

**/src/index.ts**
```javascript
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";

import App from "./App";
import { worker } from "./mocks/worker";
if (process.env.NODE_ENV === "development") {
  worker.start();
}

const rootElement = document.getElementById("root");
const root = createRoot(rootElement);

root.render(
  <StrictMode>
    <App />
  </StrictMode>
);
```
---
- **사용**

**/src/mocks/api/data/testData.ts**
```javascript
export const testData = {
  email: 'test@gmail.com'
}
```

**/src/mocks/handlers.ts**
```javascript
import { rest } from 'msw';
import { testData } from './data/testData';

const handlers = [
  rest.get('/post/api/users', (req, res, ctx) => {
    return res(ctx.status(200), ctx.json(testData));
  }),
  rest.post('post/api/register', (req, res, ctx) => {
    return res(ctx.status(200), ctx.json(res));
  }),
];

export default handlers;
```
---
- **에러**<br>
mockServiceWorker.js 에러시
<img width="200" alt="msw-2" src="https://user-images.githubusercontent.com/96574345/220067620-67e60276-458a-4048-8eca-6cb8b9a91926.png">

**.eslintrc.json** 코드추가하세요

<img width="400" alt="msw-3" src="https://user-images.githubusercontent.com/96574345/220067595-40225c40-6b50-4945-8904-835b30f53a2c.png">
<br />

## 더 자세히
- https://www.daleseo.com/mock-service-worker/
- https://fe-developers.kakaoent.com/2022/220825-msw-integration-testing/