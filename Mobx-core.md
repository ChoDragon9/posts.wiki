### Creating observable state
#### class + makeObservable
```js
import {action, computed, flow, makeObservable, observable} from 'mobx';

class Doubler {
  value;

  constructor(value) {
    makeObservable(this, {
      value: observable,
      double: computed,
      increment: action,
      fetch: flow
    });
    this.value = value
  }

  get double() {
    return this.value * 2
  }

  increment() {
    this.value++
  }

  *fetch() {
    const response = yield fetch("/api/value");
    this.value = response.json()
  }
}
```

#### factory function + makeAutoObservable
```jsx
import {makeAutoObservable} from 'mobx';

function createDoubler (value) {
  return makeAutoObservable({
    value,
    get double() {
      return this.value * 2
    },
    increment() {
      this.value++
    }
  })
}
```