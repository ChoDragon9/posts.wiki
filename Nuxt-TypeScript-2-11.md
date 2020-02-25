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

#### Nuxt 최신 버전 설치
> [공식 가이드 문서](https://nuxtjs.org/guide/upgrading#npm)

`create-nuxt-app`으로 설치시 `nuxt@2.0.0`가 설치된다. 최신 버전으로 설치하기 위해서는 다음과 같이 해야 한다.