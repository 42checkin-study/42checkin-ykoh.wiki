코드를 수정할 때마다 수정된 내용을 확인하기 위해 매번 서버를 재실행주어야 합니다.  
하지만, `nodemon`을 사용하면 코드의 변화를 감지하여 서버를 자동으로 재실행해줄 수 있습니다. 

## nodemon
nodemon의 설명은 다음과 같습니다(https://nodemon.io/).

> Nodemon is a utility depended on by over 1.5 million projects, _**that will monitor for any changes in your source and automatically restart your server**_. Perfect for development.

## 설치

다음의 커맨드로 설치할 수 있습니다.
```
npm install -D nodemon
```

## npm command 수정
`nodemon`을 사용하기 위해, `package.json`에서 아래부분을 찾아 다음과 같이 수정하였습니다.
```json
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "dev": "nodemon ./src/server.ts"
  },
```

## 사용하기
`npm run dev` 커맨드를 통해, 서버를 실행하고 `*.ts` 파일을 수정하면 저절로 재시작되는 것을 확인할 수 있습니다.

