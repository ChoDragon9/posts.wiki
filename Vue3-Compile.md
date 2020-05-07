## Virtual DOM Rewrite

#### Template
```html
<Comp></Comp>
<div>
  <span></span>
</div>
```

#### Compiler output
```js
render() {
  const Comp = resolveComponent('Comp', this)
  return createFragment([
    createComponentVNode(Comp, null, null, 0),
    createElementVNode('div', null, [
      createElementVNode('div', null, null, 0) 
    ], 2),
  ], 8)
}
```

## Optimized Slots Generation

#### Template
```html
<Comp>
  <div>{{ hello }}</div>
</Comp>
```

#### Compiler output
```js
render() {
  return h(Comp, null, {
    default: () => [h('div', this.hello)]
  }, 16)
}
```

## Static Tree Hoisting

#### Template
```html
<div>
  <span class="foo">
    Static
  </span>
  <span>
    {{ dynamic }}
  </span>
</div>
```

#### Compiler output
```js
const __static1 = h('span', {
  class: 'foo'
}, 'Static')

render() {
  return h('div', [
    __static1,
    h('span', this.dynamic)
  ])
}
```


## Static Props Hoisting

#### Template
```html
<div id="foo" class="bar">
  {{ text }}
</div>
```

#### Compiler output
```js
const __props1 = {
  id: 'foo',
  class: 'bar'
}

render() {
  return h('div', __props1, this.text)
}
```