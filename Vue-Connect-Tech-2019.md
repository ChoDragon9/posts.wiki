### 상태관리
> https://www.vuemastery.com/conferences/connect-tech-2019/managing-state-in-vuejs

#### What is Vuex?
- Store Model for State
- Reduces the paths where data is mutated
- Introduces more concepts (complexity)

#### Flow
```
Vue Components =[Dispatch]=> Actions =[Commit]=> 
Mutations =[Mutate]=> State =[Render]=> Vue Components
```

Vue 컴포넌트의 상태관리는 Vuex를 통해서 한다.


#### 컴포넌트 디자인 패턴
Props를 통한 컴포넌트 디자인은 복잡하다. Slot을 통해 해결할 수 있다.

Scoped slots을 사용하면 자식 컴포넌트에 전달한 상태를 부모에서 사용할 수있다. 반복에 대한 처리를 자식에서 하고 부모는 어떤 것을 표시할지 선택할 수 있다.

마지막장쯤에는 언제 리팩토링이 필요한가에 대한 내용도 다룬다.

https://www.vuemastery.com/conferences/connect-tech-2019/fundamental-component-design-patterns/