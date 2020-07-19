## 글의 목적
현대에 들어서 유명 오픈소스들이 Low Level API를 제공하는 흐름을 보인다. 내 생각에는 대표적으로 React Hook과 Vue Composition API가 있다. 이 Low Level API를 사용하면 아키텍처 레벨에서 제공하는 오픈소스들을 대체 가능할 것으로 보인다. Low Level API를 제공함으로써 오픈소스측이 아닌 사용자측에서 아키텍처 설계 책임을 좀 더 부여했다고 생각한다.

하지만 아키텍처 설계 시, Low Level API를 사용한 설계는 익숙하지 않았다. 그래서 이번 기회에 리서치한 내용을 정리했다.

## 개요
Low Level API는 상태를 다루는 API를 제공한 것으로 보인다. 여기서 이야기하는 상태는 UI의 ON/OFF 상태를 의미하기도 하고 API 응답 데이터를 담는 상태도 의미한다. 이 모든 것들을 이 글에서 상태라고 정의하겠다.

MVVM 패턴이 유명 오픈소스들인 React, Vue에 적용되어 View는 HTML 또는 JSX로 선언적으로 표현되고, ViewModel 또한 오픈소스의 지원으로 선언적으로 표현된다.

반면에 Model은 로직을 작성해야하는 부분임으로 Model를 다루는 방법을 이해하기 쉬우면서 쉽게 작성할 수 있어야 한다. 그러므로 Model를 다루기 위한 기능들을 API로 제공하는 것으로 보인다.

## Hook
https://ko.reactjs.org/docs/hooks-intro.html#classes-confuse-both-people-and-machines

### 발생시기
> https://ko.reactjs.org/docs/hooks-intro.html#video-introduction

- [2018.10.25 09:00AM 세션](http://conf2018.reactjs.org/event.html?sophiebits)
- [React Conf 2018](http://conf2018.reactjs.org/)에서 Sophie Alpert와 Dan Abramov는 Hook를 소개했었다.

### Hook 이란
> https://ko.reactjs.org/docs/hooks-overview.html#state-hook

여기서 `useState`가 바로 **Hook** 입니다.

```jsx
import React, { useState } from 'react';

function Example() {
  // "count"라는 새 상태 변수를 선언합니다
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```

> https://ko.reactjs.org/docs/hooks-overview.html#but-what-is-a-hook

Hook은 함수 컴포넌트에서 React state와 Lifecycle Features을 **연동(hook into)** 할 수 있게 해주는 함수다. Hook은 Class안에서는 동작하지 않는다. 대신 Class 없이 React를 사용할 수 있게 해주는 것이다.

#### Effect Hook
> https://ko.reactjs.org/docs/hooks-overview.html#effect-hook

React 컴포넌트 안에서 데이터를 가져오거나 구독하는 것을 볼 수 있다. 또한 DOM을 직접 조작하는 작업을 할 수 있다.
이런 모든 동작을 side effects 또는 effects라고 한다. 왜냐면 이런 동작은 다른 컴포넌트에 영향을 줄 수 있고, 렌더링 과정에서 구현할 수 없는 작업이기 때문이다.

`useEffect`는 함수 컴포넌트 내에서 이런 side effects를 수행할 수 있게 해준다.

```jsx
import React, { useState, useEffect } from 'react';

function Example() {
  const [count, setCount] = useState(0);

  // componentDidMount, componentDidUpdate와 비슷합니다
  useEffect(() => {
    // 브라우저 API를 이용해 문서의 타이틀을 업데이트합니다
    document.title = `You clicked ${count} times`;
  });

  return (
    <div>
      <p>You clicked {count} times</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  );
}
```

#### Hook 사용 규칙
> https://ko.reactjs.org/docs/hooks-overview.html#rules-of-hooks

Hook은 JS 함수이지만, 두 가지 규칙을 준수해야 한다.

1. 최상위에서만 Hook을 호출한다.
   - 반복문, 조건문, 중첩된 함수 내에서 Hook을 실행해서는 안된다.
2. React 함수 컴포넌트 내에서만 Hook을 호출해야 한다.
   - 일반 JS 함수에서는 Hook을 호출해서는 안된다.

### 발생이유
> https://ko.reactjs.org/docs/hooks-intro.html#motivation

## Composition API