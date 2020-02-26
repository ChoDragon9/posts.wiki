### 글의 목적
`nuxt@2.11.0`을 기준으로 [nuxt/typescript](https://typescript.nuxtjs.org/) 설정 가이드이다. 공식 가이드 문서에는 nuxt 설치와 nuxt/typescript 설치가 별도로 작성되어 있다. 그래서 설치 순서에 맞게 정리한 포스트이다.

### 설치 순서 및 세팅
설치 순서는 다음과 같다.
```bash
$ npm install -g npx # npx 설치
$ npx create-nuxt-app <project-name> # nuxt 설치
$ cd <project-name>
$ npm install --save-dev @nuxt/typescript-build
# @nuxt/typescript-runtime 설치 및 세팅
```

### 상세 설명
#### 1. npx 설치
TypeScript로 작성된 Nuxt는 `npx`를 통해서 커멘드를 실행하는 게 좋다. 기본으로 제공하는 `dev` 명령어는 TypeScript를 기반으로 실행해주지 않기 때문에 `npx` 설치는 필수이다.

[npx](https://www.npmjs.com/package/npx#description)는 `node_modules/.bin`에 설치되는 커멘드를 프로젝트 로컬에서 실행가능하도록 해주는 모듈이다.

```
$ npm install -g npx
```

#### 2. nuxt 설치
> https://nuxtjs.org/guide/installation

nuxt를 설치하는 것은 JS로 개발할 때와 동일하다. 명령어를 실행하면 다양한 옵션들을 선택할 수 있다. 프로젝트에 맞게 선택하면 된다.
```
$ npx create-nuxt-app <project-name>
```

> `package-lock.json`을 확인해보면 `nuxt@2.11.0`이 설치된것을 확인할 수 있다. 하지만 `package.json`에는 `nuxt@^2.0.0`으로 되어 있다.

#### 3. @nuxt/typescript-build 설치 및 세팅
> https://typescript.nuxtjs.org/guide/setup.html

`@nuxt/typescript-build`는 TypeScript 빌드를 위한 모듈이다. 

```
$ npm install --save-dev @nuxt/typescript-build
```

TypeScript를 빌드하기 위해서는 `nuxt.config.js` 내부에 있는 `buildModules` 옵션에 `@nuxt/typescript-build`를 추가해야 한다.

```diff
buildModules: [
+  '@nuxt/typescript-build'
],
```

그리고 TypeScript의 빌드 옵션을 설정한다. `tsconfig.json`을 만들어 아래 코드를 추가한다. 아래 코드는 공식 가이드 문서와 동일한 코드이다.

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

`*.vue` 확장자 파일을 TypeScript에서 사용하기 위해 `vue-shim.d.ts` 파일을 추가한다.
```ts
declare module "*.vue" {
  import Vue from 'vue'
  export default Vue
}
```

#### 4. @nuxt/typescript-runtime 설치 및 세팅
> https://typescript.nuxtjs.org/guide/runtime.html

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