`express`를 설치하고, `express` 서버를 띄워 `Hello world!` 를 출력해봅시다.

## express 설치

```
npm install express
npm install -D @types/express
```

## npm command 작성

`package.json` 파일에서 다음의 항목들을 수정하였습니다.
```json
  "main": "./src/server.ts",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "dev": "ts-node ./src/server.ts"
  },
```


## server.ts 파일 작성하기
`./src` 경로에 `server.ts` 파일을 작성합니다.
```ts
import express, { Application, Request, Response } from "express";

const app: Application = express();

app.get("/", (req: Request, res: Response) => {
  res.send("Hello world!");
});

app.listen(5000);
```
다음의 커맨드로 실행한 뒤 http://localhost:5000 로 접속합니다.
```
npm run dev
```