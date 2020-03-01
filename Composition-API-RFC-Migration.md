## 세팅
### 설치
```bash
npm install @vue/composition-api
```

### 플러그인
```js
import Vue from 'vue'
import VueCompositionApi from '@vue/composition-api'

Vue.use(VueCompositionApi)
```

### 어뎁터
`@vue/composition-api`은 아직 프로덕션에 적용하지 않을 것을 권고하고 있지만 적용 할만한 가치가 있다. 하지만 릴리즈 노트를 통해서 아직 변경 가능성을 확인할 수 있기 때문에 어뎁터 패턴을 통해 해결했다.
```js
export {
  defineComponent,
  onMounted,
  onBeforeMount,
  ref,
  reactive,
  toRefs,
  computed,
  watch
} from '@vue/composition-api'
```