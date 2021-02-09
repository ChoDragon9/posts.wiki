#### Quick Example
```jsx
import React from 'react';
import ReactDOM from 'react-dom';
import { makeAutoObservable } from "mobx"
import { observer } from "mobx-react"

class Timer {
  secondsPassed = 0;

  constructor (){
    makeAutoObservable(this)
  }

  increase() {
    this.secondsPassed += 1
  }

  reset() {
    this.secondsPassed = 0
  }
}

const myTimer = new Timer();

const TimerView = observer(({timer}) => (
  <button onClick={() => timer.reset()}>
    Seconds passed: {timer.secondsPassed}
  </button>
));

function App() {
  setInterval(() => {
    myTimer.increase()
  }, 1000);

  return (
    <TimerView timer={myTimer} />
  )
}

ReactDOM.render(
  <App />,
  document.getElementById('root')
);
```

#### MobX on older JavaScript environments
제품이 `Proxy`를 미지원하는 환경에서 실행될 경우 `useProxies`를 `never`로 설정한다.

```jsx
import { configure } from "mobx"

configure({ useProxies: "never" }) // Or "ifavailable".
```