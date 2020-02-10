- Decorator
- post-fixed: `!:`
  - https://www.typescriptlang.org/docs/handbook/release-notes/typescript-2-7.html#definite-assignment-assertions
- ?:
- class
  - readonly
- enum
- Tuple
- Optional Chaining
- as
- Pick
- Partial
- type
- |, &
- void, string[], number, string, boolean, any
  - void: 명령-쿼리 분리 원칙에서 명령을 식별하기 좋음
- () => void
- keyof
- Generic
- interface, extends
- key 선언
  - `[key: <Type>]: <Type>`
  - `[key in <Enum>]: <Type>`
- declare
- namespace

### 커스텀
- PickValue
```ts
type PickValue<T, K extends keyof T> = T[K]
```