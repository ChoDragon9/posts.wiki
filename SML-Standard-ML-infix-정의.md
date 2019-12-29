### 중위연산자
`infix`를 사용하여 함수를 중위연산자로 정의할 수 있다.

```
val add = fn (a, b) => a + b
infix add
val seven = 2 add 5; (* 7 *)
```

함수를 선언하기 전에 `infix`를 선언할 수 있다. 하지만 인자가 무엇인지 비교적 구분하기 어렵다.

```
infix minus
fun x minus y = x - y
val four = 8 minus 4; (* 4 *)
```