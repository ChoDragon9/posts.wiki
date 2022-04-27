## 특정
- Function Composition
- Lazy Evaluation
- Concurrent
- Type Inference

### Function Composition
- `pipe`를 활용한 함수 조합
- Promise를 사용해도 직접 다룰 필요 없음

```ts
pipe(
  Promise.resolve(1),
  a => a + 1,
  async b => b + 1,
  c => c + 1,
).then(console.log) // 4
```

### Lazy Evaluation
아래와 같은 코드를 사용하곤 하는 데, 배열 사이즈가 작을 때는 정상적으로 동작된다.

```ts
[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]
  .filter((a) => a % 2 === 0) // [0, 2, 4, 6, 8]
  .slice(0, 2), // [0, 2]
  .map((a) => a * a) // [0, 4]
  .reduce(sum); // 4
```

하지만 배열 사이즈가 커지면 실행속도가 저하된다.
`pipe`를 사용하면 필요한 부분만 평가를 하게 된다.

```ts
pipe(
  [0, 1, 2, 3, 4, 5, 6, 7, 8, 9],
  filter((a) => a % 2 === 0), // [0, 2]
  map((a) => a * a), // [0, 4]
  take(2), // [0, 4]
  reduce(sum) // 4
)
```

Lazy Evaluation을 하기 때문에 배열 사이즈를 Infinity로 지정해도 안전하게 동작한다. 

```ts
pipe(
  range(Infinity),
  filter((a) => a % 2 === 0), // [0, 2]
  map((a) => a * a), // [0, 4]
  take(2), // [0, 4]
  reduce(sum) // 4
)
```

### Concurrency
`concurrent`를 사용해서 비동기 동작를 동시에 여러개를 평가할 수 있다.
아래와 같은 코드를 실행했을 때 5초 정도 시간이 소요된다.

```ts
const fetchApi = page =>
  new Promise(resolve => {
    setTimeout(() => resolve(page), 1000)
  })

const start = Date.now();
pipe(
  range(Infinity),
  toAsync,
  map(fetchApi),
  filter(a => a % 2 === 0),
  take(3),
  each(console.log)
).then(() => {
  console.log((Date.now() - start) / 1000); // 5
})
```

하지만 `concurrent`를 사용하면 2초 정도 시간이 소요된다.

```ts
const fetchApi = page =>
  new Promise(resolve => {
    setTimeout(() => resolve(page), 1000)
  })

const start = Date.now();
pipe(
  range(Infinity),
  toAsync,
  map(fetchApi),
  filter(a => a % 2 === 0),
  take(3),
  concurrent(3),
  each(console.log)
).then(() => {
  console.log((Date.now() - start) / 1000); // 2
})
```

또한 `concurrent`은 `Iterable`의 길이가 변경되기 전에 적용되므로 위치를 변경해도 항상 동일하다.


```ts
const fetchApi = page =>
  new Promise(resolve => {
    setTimeout(() => resolve(page), 1000)
  })

const start = Date.now();
pipe(
  range(Infinity),
  toAsync,
  map(fetchApi),
  concurrent(3),
  filter(a => a % 2 === 0),
  take(3),
  each(console.log)
).then(() => {
  console.log((Date.now() - start) / 1000); // 2
})
```

## 기반 기술
### `pipe`에서 Promise를 직접 다루지 않아도 되는 이유?
인스턴스가 Promise일 경우, `then`으로 처리함. - [코드 위치](https://github.com/marpple/FxTS/blob/main/src/pipe1.ts#L16)


### `concurrent`의 위치 변경을 해도 동시성으로 동작하는 이유?
`AsyncIteractor`를 `length` 만큼 내부적으로 순회를 하기 때문에 동시성으로 동작함. - [코드 위치](https://github.com/marpple/FxTS/blob/main/src/Lazy/concurrent.ts#L136)
