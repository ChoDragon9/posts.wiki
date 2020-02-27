## [Composition API RFC](https://vue-composition-api-rfc.netlify.com/)

### Drawbacks

#### Overhead of Introducing Refs
Ref is technically the only "new" concept introduced in this proposal. It is introduced in order to pass reactive values around as variables without relying on access to `this`. The drawbacks are:

1. When using the Composition API, we will need to constantly distinguish refs from plain values and objects, increasing the mental burden when working with the API. <br><br> The mental burden can be greatly reduced by using a naming convention (e.g. suffixing all ref variables as xxxRef), or by using a type system. On the other hand, due to the improved flexibility in code organization, component logic will more often be isolated into small functions where the local context is simple and the overhead of refs are easily manageable.

2. Reading and mutating refs are more verbose than working with plain values due to the need for `.value`. <br><br>
Some have suggested compile-time syntax sugar (similar to Svelte 3) to solve this. While it is technically feasible, we do not believe it would make sense as the default for Vue (as discussed in Comparison with Svelte). That said, this is technically feasible in userland as a Babel plugin.

We have discussed whether it is possible to completely avoid the Ref concept and use only reactive objects, however:

- Computed getters can return primitive types, so a Ref-like container is unavoidable.
- Composition functions expecting or returning only primitive types also need to wrap the value in an object just for reactivity's sake. It's very likely that users will end up inventing their own Ref like patterns (and causing ecosystem fragmentation) if there is not a standard implementation provided by the framework.

#### Ref vs. Reactive
Understandably, users may get confused regarding which to use between ref and reactive. First thing to know is that you will need to understand both to efficiently make use of the Composition API. Using one exclusively will most likely lead to esoteric workarounds or reinvented wheels.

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
