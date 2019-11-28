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