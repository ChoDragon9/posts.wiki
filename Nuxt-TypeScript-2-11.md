### 글의 목적
`nuxt@2.11.0`을 기준으로 [nuxt/typescript](https://typescript.nuxtjs.org/) 설정 가이드이다. 공식 가이드 문서에는 nuxt 설치와 nuxt/typescript 설치가 별도로 작성되어 있다. 그래서 설치 순서에 맞게 정리한 포스트이다.

### 설치 순서 및 환경설정
설치 순서는 다음과 같다.
```bash
$ npm install -g npx # npx 설치
$ npx create-nuxt-app <project-name> # nuxt 설치
$ cd <project-name>
$ npm install --save-dev @nuxt/typescript-build
```

그리고 몇가지 환경설정이 필요하다.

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
