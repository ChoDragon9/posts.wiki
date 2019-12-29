### 리스트
> 리스트는 메모리상에서 연속적으로 값이 할당된 자료형이다.

리스트를 선언할 때는 자바스크립트와 유사하게 선언 가능하다.

```
val numbers = [1, 3, 3, 7, 229, 230, 248]  (* : int list *)
val names = [ "Fred", "Jane", "Alice" ]    (* : string list *)
val groups = [ [ "Alice", "Bob" ],
               [ "Huey", "Dewey", "Louie" ],
               [ "Bonnie", "Clyde" ] ]     (* : string list list *)
```

#### 리스트 사이즈
```
val numbers = [1, 2, 3]
val count = List.length numbers (* 3 *)
```

#### 리스트 사이즈