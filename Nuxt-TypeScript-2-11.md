### 글의 목적
`nuxt@2.11.0`을 기준으로 [nuxt/typescript](https://typescript.nuxtjs.org/) 설정 가이드이다. 공식 가이드 문서에는 nuxt 설치와 nuxt/typescript 설치가 별도로 작성되어 있다. 그래서 설치 순서에 맞게 정리한 포스트이다.

### 설치 및 설정
먼저 개발환경을 잡기 위해서 필요할 모듈 설치와 환경설정이 필요하다.

#### NPX 설치
TypeScript로 작성된 Nuxt는 `npx`를 통해서 커멘드를 실행하는 게 좋다. 기본으로 제공하는 `dev` 명령어는 TypeScript를 기반으로 실행해주지 않기 때문에 `npx` 설치는 필수이다.

[npx](https://www.npmjs.com/package/npx#description)는 `node_modules/.bin`에 설치되는 커멘드를 프로젝트 로컬에서 실행가능하도록 해주는 모듈이다.

```
$ npm install -g npx
```

#### Nuxt 프로젝트 설치
> [공식 가이드 문서](https://nuxtjs.org/guide/installation)를 참고한다.

Nuxt를 설치하는 것은 JS로 개발할 때와 동일하다. 이 명령어를 실행하면 **UI Framework**와 **Server-side Framework** 선택이 나온다. 원하는 Framework를 선택하면 된다.
```
$ npx create-nuxt-app <project-name>
```

##### nuxt 버전
`package-lock.json`을 확인해보면 `nuxt@2.11.0`이 설치된것을 확인할 수 있다. 하지만 `package.json`에는 `nuxt@^2.0.0`으로 되어 있다.

#### build 설치
> [공식 가이드 문서](https://typescript.nuxtjs.org/guide/setup.html)

```
$ npm install --save-dev @nuxt/typescript-build
```

`nuxt.config.js`에 `buildModules` 추가
```diff
buildModules: [
+  '@nuxt/typescript-build'
],
```

`tsconfig.json` 파일 생성 및 설정 코드 추가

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

`types` 폴더 생성 후 `types/vue-shim.d.ts`에 Vue 타입 추가
```ts
declare module "*.vue" {
  import Vue from 'vue'
  export default Vue
}
```

#### Runtime 설치
> [공식 가이드 문서](https://typescript.nuxtjs.org/guide/runtime.html)

```
$ npm install @nuxt/typescript-runtime
```

`package.json` 파일에 `scripts` 수정

```
"scripts": {
  "dev": "nuxt-ts",
  "build": "nuxt-ts build",
  "start": "nuxt-ts start",
  "generate": "nuxt-ts generate",
}
```

#### @typescript-eslint/parser 추가
```
$ npm install --save-dev @typescript-eslint/parser @nuxtjs/eslint-config-typescript
```

.eslintrc.js 수정

```diff
parserOptions: {
- parser: 'babel-eslint'
+ parser: '@typescript-eslint/parser'
},
extends: [
+ '@nuxtjs/eslint-config-typescript',
],
```