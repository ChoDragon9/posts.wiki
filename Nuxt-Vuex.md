### Classic
#### `/store/index.ts`
```ts
export const state = () => ({
  count: 0
})

export const mutations = {
  upCount(state) {
    state.count++
  },
  downCount(state) {
    state.count--
  }
}

export const actions = {
  fetchUpCount(context) {
    setTimeout(() => {
      context.commit('upCount')
    }, 5000)
  },
  fetchDownCount(context) {
    setTimeout(() => {
      context.commit('downCount')
    }, 5000)
  }
}
```
#### `/pages/index.vue`
```html
<div>
  {{ count }}
  <input type="button" value="Fetch Up" @click="fetchUpCount()" />
  <input type="button" value="Fetch Down" @click="fetchDownCount()" />
</div>
```
```ts
import Component from 'vue-class-component'
import { Vue, State, Action } from 'nuxt-property-decorator'

@Component({})
class MyPage extends Vue {
  @State count
  @Action fetchUpCount
  @Action fetchDownCount
}

export default MyPage
```
### Modules