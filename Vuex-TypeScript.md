Vuex는 이벤트 기반 API로 정의측과 사용측이 루즈하게 연결되어 있다.

### Types
#### vuex custom
```ts
import { Action, Mutation } from 'vuex'

export type CustomActionTree<S, R, T extends string = string> = {
  [key in T]: Action<S, R>
}

export type CustomMutationTree<S, T extends string = string> = {
  [key in T]: Mutation<S>
}
```
#### 모듈 타입
```ts
import { CounterActions, CounterMutations } from '~/store/counter.enum'
import { CustomActionTree, CustomMutationTree } from '~/store/vuex-custom'

export type RootState = null

export type CounterModuleState = {
  count: number
}
export type CounterModuleMutations = CustomMutationTree<
  CounterModuleState,
  CounterMutations
>
export type CounterModuleActions = CustomActionTree<
  CounterModuleState,
  RootState,
  CounterActions
>
```

### Store
#### enum
```ts
export enum CounterMutations {
  UpCount = 'upCount',
  DownCount = 'downCount'
}
export enum CounterActions {
  UpCount = 'upCount',
  DownCount = 'downCount'
}
```

#### counter
```ts
import {
  CounterModuleActions,
  CounterModuleMutations,
  CounterModuleState
} from '~/store/counter'
import { CounterMutations } from '~/store/counter.enum'

export const state = (): CounterModuleState => ({
  count: 0
})

export const mutations: CounterModuleMutations = {
  upCount(state) {
    state.count++
  },
  downCount(state) {
    state.count--
  }
}

export const actions: CounterModuleActions = {
  upCount(context) {
    context.commit(CounterMutations.UpCount)
  },
  downCount(context) {
    context.commit(CounterMutations.DownCount)
  }
}
```
