#### State
```jsx
import { makeAutoObservable } from "mobx"

class Timer {
  secondsPassed = 0;

  constructor() {
    makeAutoObservable(this)
  }

  increaseTimer() {
    this.secondsPassed += 1
  }
}

export const myTimer = new Timer();
```

#### Props
```jsx
import { observer } from "mobx-react-lite"

const TimerView = observer(({timer}) => (
  <span>Seconds passed: {timer.secondsPassed}</span>
));

ReactDOM.render(<TimerView timer={myTimer} />, document.body);
```

#### Global variables
```jsx
import { observer } from "mobx-react-lite"

const TimerView = observer(() => (
  <span>Seconds passed: {myTimer.secondsPassed}</span>
));

ReactDOM.render(<TimerView />, document.body);
```

#### useState
```jsx
const TimerView = observer(() => {
  const [timer] = React.useState(() => myTimer);
  return <span>Seconds passed: {timer.secondsPassed}</span>
});

ReactDOM.render(<TimerView />, document.body);
```