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