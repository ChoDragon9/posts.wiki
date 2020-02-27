## [Composition API RFC](https://vue-composition-api-rfc.netlify.com/)

### 문제점(Drawbacks)

#### Overhead of Introducing Refs
> Ref is technically the only "new" concept introduced in this proposal. It is introduced in order to pass reactive values around as variables without relying on access to `this`. The drawbacks are:

Ref는 기술적으로 이 제안에서 소개된 유일한 새로운 개념이다. `this`에 대한 엑세스에 의존하지 않고 반응값을 변수로 전달하기 위해 도입되었다. 단점은:

> 1. When using the Composition API, we will need to constantly distinguish refs from plain values and objects, increasing the mental burden when working with the API. <br><br> The mental burden can be greatly reduced by using a naming convention (e.g. suffixing all ref variables as xxxRef), or by using a type system. On the other hand, due to the improved flexibility in code organization, component logic will more often be isolated into small functions where the local context is simple and the overhead of refs are easily manageable.

1. 컴포지션 API를 사용할 때, API와 작업 할 때 정식적 부담을 증가 시켜서 참조값과 일반값 및 객체를 지속적으로 구분해야 한다.
<br><br>
명명 규칙(예: 모든 참조 변수를 `xxxRef`로 접미사)을 사용하거나 타입 시스템을 사용하면 정식적 부담을 크게 줄일 수 있습니다. 반면, 코드 구성의 유연성이 향상되어 구성 요소 로직이 로컬 컨텍스트가 단순하고 `refs`의 오버 헤드를 쉽게 관리 할 수있는 작은 기능으로 분리하는 경우가 더 많습니다.

> 2. Reading and mutating refs are more verbose than working with plain values due to the need for `.value`. <br><br>
Some have suggested compile-time syntax sugar (similar to Svelte 3) to solve this. While it is technically feasible, we do not believe it would make sense as the default for Vue (as discussed in Comparison with Svelte). That said, this is technically feasible in userland as a Babel plugin.

2. `refs`를 읽고 변경하는 것은 `.value`가 필요하기 때문에 일반값으로 작업하는 것보다 더 장황합니다. <br><br>
Some have suggested compile-time syntax sugar (similar to Svelte 3) to solve this. While it is technically feasible, we do not believe it would make sense as the default for Vue (as discussed in Comparison with Svelte). That said, this is technically feasible in userland as a Babel plugin.

> We have discussed whether it is possible to completely avoid the Ref concept and use only reactive objects, however:

그러나 Ref 개념을 완전히 피하고 반응성 객체만 사용할 수 있는지 여부에 대해 논의했습니다.

> - Computed getters can return primitive types, so a Ref-like container is unavoidable.
> - Composition functions expecting or returning only primitive types also need to wrap the value in an object just for reactivity's sake. It's very likely that users will end up inventing their own Ref like patterns (and causing ecosystem fragmentation) if there is not a standard implementation provided by the framework.

- 계산된 게터는 기본 유형을 반환 할 수 있으므로 Ref와 유사한 컨테이너는 피할수 없습니다.
- 프리미티브 타입만 예상하거나 반환하는 컴포지션 함수는 반응성을 위해 오브젝트의 값을 랩핑해야 한다.

#### Ref vs. Reactive
> Understandably, users may get confused regarding which to use between ref and reactive. First thing to know is that you will need to understand both to efficiently make use of the Composition API. Using one exclusively will most likely lead to esoteric workarounds or reinvented wheels.

당연히, 사용자는 `refs`과 `reactive` 사이에서 어느 것을 사용해야 할지 혼동 될 수 있습니다. 알아야 할 첫 번째 사항은 Composition API를 효율적으로 사용하려면 두 가지를 모두 이해해야한다는 것입니다. 하나를 독점적으로 사용하면 난해한 해결 방법이나 바퀴가 재발견 될 가능성이 높습니다.

The difference between using ref and reactive can be somewhat compared to how you would write standard JavaScript logic:

```js
// style 1: separate variables
let x = 0
let y = 0

function updatePosition(e) {
  x = e.pageX
  y = e.pageY
}

// --- compared to ---

// style 2: single object
const pos = {
  x: 0,
  y: 0
}

function updatePosition(e) {
  pos.x = e.pageX
  pos.y = e.pageY
}
```

- If using `ref`, we are largely translating style (1) to a more verbose equivalent using refs (in order to make the primitive values reactive).
- Using `reactive` is nearly identical to style (2). We only need to create the object with `reactive` and that's it.

However, the problem with going `reactive`-only is that the consumer of a composition function must keep the reference to the returned object at all times in order to retain reactivity. The object cannot be destructured or spread:

```js
// composition function
function useMousePosition() {
  const pos = reactive({
    x: 0,
    y: 0
  })

  // ...
  return pos
}

// consuming component
export default {
  setup() {
    // reactivity lost!
    const { x, y } = useMousePosition()
    return {
      x,
      y
    }

    // reactivity lost!
    return {
      ...useMousePosition()
    }

    // this is the only way to retain reactivity.
    // you must return `pos` as-is and reference x and y as `pos.x` and `pos.y`
    // in the template.
    return {
      pos: useMousePosition()
    }
  }
}
```

The `toRefs` API is provided to deal with this constraint - it converts each property on a reactive object to a corresponding ref:

```js
function useMousePosition() {
  const pos = reactive({
    x: 0,
    y: 0
  })

  // ...
  return toRefs(pos)
}

// x & y are now refs!
const { x, y } = useMousePosition()
```

To sum up, there are two viable styles:

1. Use `ref` and `reactive` just like how you'd declare primitive type variables and object variables in normal JavaScript. It is recommended to use a type system with IDE support when using this style.
2. Use `reactive` whenever you can, and remember to use `toRefs` when returning reactive objects from composition functions. This reduces the mental overhead of refs but does not eliminate the need to be familiar with the concept.

At this stage, we believe it is too early to mandate a best practice on `ref` vs. `reactive`. We recommend you to go with the style that aligns with your mental model better from the two options above. We will be collecting real world user feedback and eventually provide more definitive guidance on this topic.

#### Verbosity of the Return Statement
Some users have raised concerns about the return statement in `setup()` being verbose and feeling like boilerplate.

We believe an explicit return statement is beneficial for maintainability. It gives us the ability to explicitly control what gets exposed to the template, and serves as the starting point when tracing where a template property is defined in a component.

There were suggestions to automatically expose variables declared in `setup()`, making the return statement optional. Again, we don't think this should be the default since it would go against the intuition of standard JavaScript. However, there are possible ways to make it less of a chore in userland:

- IDE extension that automatically generates the return statement based on variables declared in `setup()`
- Babel plugin that implicitly generates and inserts the return statement

#### More Flexibility Requires More Discipline
Many users have pointed out that while the Composition API provides more flexibility in code organization, it also requires more discipline from the developer to "do it right". Some worry that the API will lead to spaghetti code in inexperienced hands. In other words, while the Composition API raises the upper bound of code quality, it also lowers the lower bound.

We agree with that to a certain extent. However, we believe that:

1. The gain in the upper bound far outweighs the loss in the lower bound.
2. We can effectively address the code organization problem with proper documentation and community guidance.

Some users used Angular 1 controllers as examples of how the design could lead to poorly written code. The biggest difference between the Composition API and Angular 1 controllers is that it doesn't rely on a shared scope context. This makes it significantly easier to split out logic into separate functions, which is the core mechanism of JavaScript code organization.

Any JavaScript program starts with an entry file (think of it as the `setup()` for a program). We organize the program by splitting it into functions and modules based on logical concerns. The Composition API enables us to do the same for Vue component code. In other words, skills in writing well-organized JavaScript code translates directly into skills of writing well-organized Vue code when using the Composition API.

---

### [Vue 3 Cheat Sheet](https://www.vuemastery.com/vue-3-cheat-sheet)

### [Why the Composition API](https://www.vuemastery.com/courses/vue-3-essentials/why-the-composition-api)

#### Why the Composition API?
- Limitations of Vue 2
- The Vue 3 solution

#### Vue 2
- Readability as components grow
- Code reuse patterns have drawbacks
- Limited TypeScript Support

#### The first limitation with Vue 2
- Large components can become hard to read & maintain
- Eventually we might want to add search filters and pagination.
  - Logical concerns (features) are organized by component option.
  - Options are:
    - components
    - props
    - data
    - computed
    - methods
    - lifecycle methods

##### Writing Composition Functions
```js
export default {
  setup() {
    return { ...useSearch(), ...useSorting() }
  }
}
function useSearch() {}
function useSorting() {}
```
- Composition Functions: `useSearch`, `useSorting`

#### The second limitation with Vue 2
- No perfect way to reuse logic between components
- How would we extract functionality? (Three ways in Vue 2)
  - Mixins
    - [Good] Organized by feature
    - [Bad] Conflict prone
    - [Bad] Unclear relationships
    - [Bad] Not easily reusable
  - Mixin Factories
    - [Desc] Functions that return a customized version of a mixin
    - [Good] Easily Reusable
    - [Good] Clearer Relationships
    - [Bad] Weak Namespacing
    - [Bad] Implicit property additions
    - [Bad] No instance access at runtime
  - Scoped Slots
    - [Good] Solves Mixin Problems
    - [Bad] Increase indentation
    - [Bad] Lots of configuration
    - [Bad] Less flexible
    - [Bad] Less performant

#### Composition Functions
- [Good] Less code
- [Good] Familiar functions
- [Good] Extremely flexible
- [Good] Tooling friendly
- [Bad] Advanced syntax

### [Composing Functionality With The New Vue APIs](https://www.vuemastery.com/conferences/connect-tech-2019/composing-functionality-with-the-new-vue-apis/)
> Composition API 목적, 라이브 코딩, Composition API 장점 순서로 설명

#### What is the goal of composition API?
- [Main] Composing Functionality
  - Portable Functionality
  - Composable abstractions

#### Why the new API?
- Current solutions
  - Mixins
  - Renderless components
- Issues with Mixins
  - Implicit property addition
  - Properties can conflict, and namespacing is messy
  - Managing logic within template is sketchy

### [Design Principles of Vue 3.0](https://youtu.be/WLpLYhnGqPA?t=710)

#### Options API & Composition API
> Why introduce "another way of doing things"

##### Options API
- Intuitive and easy to get started with
- Scalability issues in large scale applications

##### Composition API
- Purely additive
- Can be used alongside Options API
- Provides more flexible code organization & logic reuse capabilities
- Provides excellent TypeScript support
