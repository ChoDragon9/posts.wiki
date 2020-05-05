Vue는 Vue.compile를 통해 `<template>`를 Virtual DOM으로 만든다.
각 요소별로 어떻게 변경하는 지 정리해봤다.

### Template
#### Input
```html
<h1>{{blogTitle}}</h1>
```
#### Output
```js
render: function (createElement) {
  return createElement('h1', this.blogTitle)
}
```

### `v-if`, `v-for`
#### Input
```html
<ul v-if="items.length">
  <li v-for="item in items">{{ item.name }}</li>
</ul>
<p v-else>No items found.</p>
```

#### Output
```js
props: ['items'],
render: function (createElement) {
  if (this.items.length) {
    return createElement('ul', this.items.map(function (item) {
      return createElement('li', item.name)
    }))
  } else {
    return createElement('p', 'No items found.')
  }
}
```

### `v-model`
#### Input
```html
<input v-model="text">
```

#### Output
```js
props: ['value'],
render: function (createElement) {
  var self = this
  return createElement('input', {
    domProps: {
      value: self.value
    },
    on: {
      input: function (event) {
        self.$emit('input', event.target.value)
      }
    }
  })
}
```