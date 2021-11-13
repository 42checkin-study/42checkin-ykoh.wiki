## version
LTS 버전을 사용하기 위해, https://nodejs.org/ko/download/releases/ 링크를 참고하였습니다.

> Now using node v16.13.0 (npm v8.1.0)

## package.json

`npm init` 커맨드로 package.json 파일을 생성한 뒤 아래와 같이 일부 수정하였습니다.

```json
{
  "name": "42checkin",
  "version": "0.1.0",
  "description": "42checkin clone coding",
  "main": "index.ts",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "repository": {
    "type": "git",
    "url": "git+https://github.com/ykoh42/42checkin.git"
  },
  "author": "ykoh42",
  "license": "MIT",
  "bugs": {
    "url": "https://github.com/ykoh42/42checkin/issues"
  },
  "homepage": "https://github.com/ykoh42/42checkin#readme"
}

```

## ts-node
다음과 같은 패키지를 설치합니다(https://typestrong.org/ts-node/docs/installation).

```sh
npm install -D typescript
npm install -D ts-node
npm install -D @types/node
```

## tsconfig.json
ts-node를 사용하면 tsconfig.json 파일이 없을 시, @tsconfig/bases 에서 적절한 config를 사용한다고 합니다(https://typestrong.org/ts-node/docs/configuration#default-config).

하지만, 나중에 tsconfig를 수정할 것을 대비하여, 명시적으로 작성해줄 것입니다.

tsconfig에 대해 잘 알 지 못하기 때문에, 다음의 링크를 참고하여 작성하였습니다.
- https://typestrong.org/ts-node/docs/configuration#via-tsconfigjson-recommended
- https://github.com/tsconfig/bases#node-16-tsconfigjson

```sh
npm install -D @tsconfig/node16
```
#### tsconfig.json
```json
{
  "extends": "@tsconfig/node16/tsconfig.json",

  // Most ts-node options can be specified here using their programmatic names.
  "ts-node": {
    // It is faster to skip typechecking.
    // Remove if you want ts-node to do typechecking.
    "transpileOnly": true,

    "files": true,

    "compilerOptions": {
      // compilerOptions specified here will override those declared below,
      // but *only* in ts-node.  Useful if you want ts-node and tsc to use
      // different options with a single tsconfig.json.
    },

    "include": [
      "src/**/*.ts"
    ],
    
    "exclude": [
      "node_modules"
    ]
  },
  "compilerOptions": {
    // typescript options here
  }
}
```

## prettier eslint 설정 추가..?(고민중)


## .gitignore
repo에 원하지 않는 파일이 업로드되지 않도록 gitignore파일을 설정합니다.

```
node_modules/
```
