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
      increment: action
    });
    this.value = value
  }

  get double() {
    return this.value * 2
  }

  increment() {
    this.value++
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

#### observable
```jsx
import {action, observable} from 'mobx';

const state = observable({
  value: 0,
  get double() {
    return this.value * 2
  }
});
const increment = action(state => {
  state.value++
});
```

### Updating state using actions
#### makeObservable
```js
import {action, makeObservable, observable} from 'mobx';

class Doubler {
  value = 0;
  constructor(value) {
    makeObservable(this, {
      value: observable,
      increment: action
    })
  }
  increment() {
    this.value++;
    this.value++
  }
}
```

#### makeAutoObservable
```js
import {makeAutoObservable} from 'mobx';

class Doubler {
  value = 0;
  constructor(value) {
    makeAutoObservable(this)
  }
  increment() {
    this.value++;
    this.value++
  }
}
```

#### action()
```js
import {action, observable} from 'mobx';

const state = observable({ value: 0});
const increment = action(state => {
  state.value++;
  state.value++
});

increment(state);
```