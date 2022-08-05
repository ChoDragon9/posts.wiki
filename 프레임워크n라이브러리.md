- [오픈 소스 정리](오픈-소스-정리)
- [Mobx](http://woowabros.github.io/experience/2019/01/02/kimcj-react-mobx.html)
- [Svelte](https://lihautan.com/the-svelte-compiler-handbook/)
- [FxTS](FxTS)

#### React
- [React](React)
  - [React - Basic Theoretical Concepts](https://github.com/reactjs/react-basic)
  - [Reconciliation](https://ko.reactjs.org/docs/reconciliation.html)
  - [React Fiber Architecture](https://immigration9.github.io/react/2021/05/29/react-fiber-architecture.html)
- [How to Solve the Infinite Loop of React.useEffect()](https://dmitripavlutin.com/react-useeffect-infinite-loop/)
- React+Scss
  - 컴포넌트 파일에서 scss 파일을 읽으려면 `*.module.scss` 형태로 사용해야 함
- React+TypeScript
  - Class 컴포넌트에서 props를 사용할 때, 타입 에러 발생 하는 경우는 React.Component의 Generic를 선언한다.
    - 예를 들면 `React.PureComponent` => `React.PureComponent<Readonly<any>>`

#### NextJs
- [NextJs](NextJs)

#### Nuxt
- [Nuxt](Nuxt)

#### RxJS
- [RxJS Immutable Object](RxJS-Immutable-Object)
- [RxJS Insight](RxJS-Insight)
- [Angular + RxJs](Angular-RxJs)

#### Angular
- webpack-bundle-analyzer
  - `ng build --stats-json` & `webpack-bundle-analyzer dist/stat.json`
- Angular 10의 OnInit 내에 async/await 동작안되는 현상
  - TS target을 es2015로 해야함.
  - Angular 11로 업그레이드 필요
  - https://angular.io/guide/migration-update-module-and-target-compiler-options#why-is-this-migration-necessary
- [Angular 철학](Angular)
- [Angular 최적화](Angular-최적화)
- [도서] Angular Development with TypeScript
  - [Angular 소개](Angular-소개)
  - [Angular 시작하기](Angular-시작하기)
  - [라우터로 내비게이션 구현하기](라우터로-내비게이션-구현하기)
  - [의존성 주입](의존성-주입)
  - [바인딩, 옵저버블, 파이프](바인딩-옵저버블-파이프)
  - [컴포넌트 통신](컴포넌트-통신)
- [사용방법정리](Angular-사용방법정리)
- [CoreModule, SharedModule](CoreModule-SharedModule)
- [SonarTS](https://github.com/SonarSource/SonarTS/blob/master/README.md) : 기술적 부채 해결
- 코딩 스타일
  - [Angular - Style Guide](https://angular.io/guide/styleguide)
  - [constructor는 의존성 바인딩만 사용](https://angular.io/tutorial/toh-pt4#call-it-in-ngoninit)
- [Angular 폴더구조](Angular-폴더구조)
- [폴더 구조 설계](폴더-구조-설계)

#### TypeScript
- [TypeScript Covariant 202101](TypeScript-Covariant-202101)
- [TypeScript Handbook](TypeScript-Handbook)
- [TypeScript 타입 선언 파일](TypeScript-타입-선언-파일)
- [TypeScript infer](TypeScript-infer)
- [TypeScript Parameters](TypeScript-Parameters)
- [TypeScript Basic](TypeScript-Basic)
- [Advanced Type](TypeScript-Advanced-Type)
- [Union Type](TypeScript-Union-Type)
- [tsconfig 컴파일 옵션](https://vomvoru.github.io/blog/tsconfig-compiler-options-kr/)
- [ECMAScript tsconfig 설정](https://www.typescriptlang.org/v2/en/tsconfig)
- [외부 라이브러리 타입 정의](외부-라이브러리-타입-정의)
- post-fixed: `!:`
  - https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-7.html#definite-assignment-assertions
- TypeScript의 types 추적안될 때
  - WebStorm > Preferences > Languages & Frameworks > TypeScript > [x] TypeScript Language Service
- type predicate
  - https://www.typescriptlang.org/docs/handbook/advanced-types.html#user-defined-type-guards
- 글로벌 변수 선언 방법: https://www.typescriptlang.org/docs/handbook/declaration-merging.html#global-augmentation
  - ```js
    import {Editor} from 'tinymce';

    declare global {
      interface Window {
        tinymce: Editor;
      }
    }
    ```
  - ```js
    window.tinymce.init();
    ```
- `const Something = <T extends Foo>(props: Props<T>) => {};` 형태로 사용하면 Foo를 구현해서 전달하는 props은 모두 대응됨
- key 추론해서 토큰 만들기
```ts
const semanticTokens = {
  colors: {
    'tds-canvas-bg': {
      _light: 'white',
      _dark: 'white',
    },
    'tds-canvas-text': {
      _light: 'gray.800',
      _dark: 'gray.800',
    }
  },
  colors2: {
    'tds-canvas-bg2': {
      _light: 'white',
      _dark: 'white',
    },
    'tds-canvas-text2': {
      _light: 'gray.800',
      _dark: 'gray.800',
    }
  },
};

type SemanticTokens = typeof semanticTokens;
type Keys = keyof SemanticTokens;
type ColorKeys<T extends Keys> = keyof SemanticTokens[T];
type Tokens = {
    [key in Keys]: `${key}.${string & ColorKeys<key>}`
}[Keys];

const colors: Tokens[] = [
    'colors.tds-canvas-bg',
    'colors.tds-canvas-text',
    'colors2.tds-canvas-bg2',
    'colors2.tds-canvas-text2'
];

```
   

#### Vite
- [vite](vite)

#### Vue
- [Vue 공통 컴포넌트 개발 팀](Vue-공통-컴포넌트-개발-팁)
- [provide inject](https://vuejs.org/v2/api/#provide-inject)
- Vue 3.0
  - [Vue Composition API](Vue-Composition-API)
  - [Vue 3 Reactivity](Vue-3-Reactivity)
  - [Design Principles of Vue 3.0](Design-Principles-of-Vue-3.0)
  - Composition API RFC
    - [Composition API RFC](Composition-API-RFC)
    - [Composition API RFC Release Note](Composition-API-RFC-Release-Note)
    - [Composition API RFC Migration](Composition-API-RFC-Migration)
- [Evan You on Proxies](Evan-You-on-Proxies)
- [Vue Connect Tech 2019](Vue-Connect-Tech-2019)
- [Vue Functional Component](https://kr.vuejs.org/v2/guide/render-function.html#%ED%95%A8%EC%88%98%ED%98%95-%EC%BB%B4%ED%8F%AC%EB%84%8C%ED%8A%B8)
- [자식 컴포넌트 DOM 사이즈 변경 감지](자식-컴포넌트-DOM-사이즈-변경-감지)
- `props: ['value']` 사용시, 커스텀 컴포넌트에서 `v-model` 사용 가능함
- [Vue Tips](https://learn-vuejs.github.io/vue-patterns/patterns/#component-conditional-rendering)
- [router-link](router-link)
- [axios 응답 데이터 SSR에 포함하기](axios-%EC%9D%91%EB%8B%B5-%EB%8D%B0%EC%9D%B4%ED%84%B0-SSR%EC%97%90-%ED%8F%AC%ED%95%A8%ED%95%98%EA%B8%B0)
- [Vue SSR + Vuex 상태 쌓이는 이슈](%5BVue-SSR---Vuex%5D-상태-쌓이는-이슈)
- [Vue Component](Vue-Component)
- [Vue Directive](Vue-Directive)
- [Vue LifeCycle](Vue-LifeCycle)
- [Vue Template Binding](Vue-Template-Binding)
- [Vue Reactive](Vue-Reactive)

#### Lodash
- [Lodash](https://github.com/ChoDragon9/es6/wiki/lodash)