### 고차 함수
값 처럼 사용할 수 있는 함수를 고차 함수라고 한다. 익명함수, 람다식, 클로저가 있다.

```
val is_large = (fn x => x > 37)
val add_them = fn (a, b) => a + b

val check = is_large(38)
val added = add_them(2, 3)
```

클로저를 정의할 수 있다.
```
val cache_num = (fn (x) => (fn (y) => x * y))
val numFn = cache_num(1)
val result = numFn(2)
```

### List.map
```
fun toAlpha 0 = "A"
  | toAlpha 1 = "B"
  | toAlpha 2 = "C"
  | toAlpha n = "Z"
val numbers = [0, 1, 2, 3, 4]
val result = List.map(toAlpha)(numbers)
(* ["A", "B", "C", "Z", "Z"] *)
```

### List.filter
```
val isLarge = fn n => n > 2
val numbers = [0, 1, 2, 3, 4]
val result = List.filter(isLarge)(numbers)
(* [3, 4] *)
```