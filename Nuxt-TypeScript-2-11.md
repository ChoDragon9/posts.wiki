### 글의 목적
2019년 8월에 nuxt 2.0.0 기반으로 nuxt/typescript를 사용하여 프로젝트 설정을 진행했다. nuxt 버전업과 nuxt/typescript 공식가이드가 오픈되어 어떤 변경이 있었는 지 그리고 어떤 부분을 잘못사용하고 있었는 지 알아보기 위해 다시 프로젝트를 설정해봤다.

### 설치
설치 순서는 다음과 같다.
```bash
$ npm install -g npx # npx 설치. create-nuxt-app을 설치하기 위함.
$ npx create-nuxt-app <project-name> # nuxt 설치
$ cd <project-name>
$ npm install --save-dev @nuxt/typescript-build
```

### 환경설정
설치가 완료되면 몇가지 환경설정이 필요하다.

먼저 TypeScript를 빌드하기 위한 설정이다. `nuxt.config.js`의 `buildModules`에 `@nuxt/typescript-build`를 추가한다.

```diff
buildModules: [
+  '@nuxt/typescript-build'
],
```

그리고 TypeScript의 빌드 옵션을 설정한다. `tsconfig.json` 파일을 추가한뒤 아래 코드를 작성한다.

```js
{
  "compilerOptions": {
    "target": "es2018",
    "module": "esnext",
    "moduleResolution": "node",
    "lib": [
      "esnext",
      "esnext.asynciterable",
      "dom"
    ],
    "esModuleInterop": true,
    "allowJs": true,
    "sourceMap": true,
    "strict": true,
    "noEmit": true,
    "baseUrl": ".",
    "paths": {
      "~/*": [
        "./*"
      ],
      "@/*": [
        "./*"
      ]
    },
    "types": [
      "@types/node",
      "@nuxt/types"
    ]
  },
  "exclude": [
    "node_modules"
  ]
}
```

마지막으로 TypeScript에서 `*.vue` 확장자 파일을 사용하기 위한 설정이다. `vue-shim.d.ts` 파일을 추가한뒤 아래 코드를 작성한다.
```ts
declare module "*.vue" {
  import Vue from 'vue'
  export default Vue
}
```
