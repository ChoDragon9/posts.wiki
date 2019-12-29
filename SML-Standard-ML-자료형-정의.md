### 자료형 정의
```
datatype color = Red | Green | Blue

fun say Red = "You are red!"
  | say Green = "You are green!"
  | say Blue = "You are blue!"

val _ = print (say(Red) ^ "\n")
val _ = print (say(Green) ^ "\n")
val _ = print (say(Blue) ^ "\n")
```

##### 실행 결과
```
You are red!
You are green!
You are blue!
datatype color = Blue | Green | Red
val say = fn : color -> string
```