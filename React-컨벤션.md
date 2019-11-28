### 글의 목적
React로 개발된 서비스의 코드리뷰를 받았는 데, React에 대한 경험이 없었다. Vue, Angular만 실무에 사용해봐서 React의 컨벤션과 개념이 생소했다.

React에서 통용되는 컨벤션인지 개발자가 작성한 코드인지 구분하기 위해 생소한 내용을 정리했다. 단순히 카테고리 형태로 정리하여 개념을 이해하는 데 초점을 뒀다.

### React 컨벤션
#### 라이프 사이클
> https://ko.reactjs.org/docs/state-and-lifecycle.html

- getDerivedStateFromProps
- shouldComponentUpdate
- render
- getSnapshotBeforeUpdate
- componentDidMount
- componentDidUpdate
- componentDidUnmount

#### Context API
> https://ko.reactjs.org/docs/context.html

- Context.Provider
- Context.Consumer

#### Hook API
> https://ko.reactjs.org/docs/hooks-intro.html

- useState : 상태 관리
- useEffect : 라이프 사이클
- useContext : 컨텍스트 사용
- useRef : 돔 접근
- useMemo, useCallback : 메모이제이션
- useReducer : 리듀서

#### Immer
> https://immerjs.github.io/immer/docs/introduction#immer

- produce : 비순수 함수를 콜백으로 사용하여 불변성을 구현해줌

#### Prefix
- with~ : 고차 컴포넌트
- set~ : 값 설정
- use~ : Hook API

#### Suffix
- ~Context : Context API
- ~Reducer : 리듀서