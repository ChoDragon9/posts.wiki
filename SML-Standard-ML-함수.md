### 함수 선언
```
fun add_them (a, b) = a + b
val test_it = add_them(1, 2) (* 3 *)
```

### 함수내 조건문
긴함수는 가독성을 위해 개행 처리 할 수 있다.

```
fun toAlpha (n) =
  if n = 0
    then "A"
  else if n = 1
   then "B"
  else "C"

val a = toAlpha(0)
val b = toAlpha(1)
val c = toAlpha(2)
```

### 제귀
```
fun factorial (n) =
  if n = 0
    then 1
  else n * factorial(n - 1)
val result = factorial(3);
```

### 함수내 변수 접근
함수내에서는 변수를 변경할 수 없다. 그리고 함수 선언 뒤에 선언된 변수가 있더라도 이전에 할당된 변수를 사용한다. 함수를 선언할 때 해당 변수를 복사해두기 때문이다.

```
val x = 2
fun answer n = n + x
val x = 1

val result = answer(1) (* 3 *)
```

### 패턴 매칭
if 대신 패턴 매칭을 통해 정의할 수 있다.

```
fun fibonacci 0 = 0
  | fibonacci 1 = 1
  | fibonacci n = fibonacci(n - 1) + fibonacci(n - 2)

val result = fibonacci(5)
```

### 이름있는 튜플을 튜플로 변환하기
```
fun rgbToTup ({r, g, b}) = (r, g, b)
val rgb = { r=0.1, g=0.2, b=0.3 }
val result = rgbToTup(rgb)
```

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