### 모듈 시스템
SML은 고급 모듈 시스템이 있어 프로그램을 계층적으로 조직된 구조로 분해할 수 있다. 논리적으로 관련된 유형 그리고 값 선언 요소들이 있다. SML 모듈은 네임스페이스 뿐 아니라 추상 자료형을 정의할 수 있는 추상화를 제공한다.

SML 모듈 시스템은 세 가지 주요 구문 구조로 이뤄진다.
`structure`, `signature` 그리고 `functor`이다.

`structure`는 타입, 예외, 값, 서브 `structure`로 구성된 **모듈**이다.

`signature`는 `structure`의 타입으로 생각되는 **인터페이스**이다. `structure`에서 제공하는 기능을 모두 정의한다.

`functor`는 `structure`에서 `structure`로의 **함수**입니다. 즉, `functor`는 일반적으로 주어진 `signature`의 `structure`인 하나 이상의 인수를 받아들이고 그 결과로 `structure`를 생성합니다. `functor`는 일반적인 데이터 구조와 알고리즘을 구현하는데 사용된다.

### Signature
`signature`는 [TypeScript의 interface](https://www.typescriptlang.org/docs/handbook/interfaces.html)과 유사하게 인터페이스를 정의한다. 약간의 다른 점은 `namespace`처럼 내부에서 `type`을 정의할 수 있고, 내부에 정의된 모든 것은 밖에서 접근할 수 없다.

```
signature RAT =
sig
  type rat
  exception DivisionByZero
  val makeRat : int * int -> rat
  val plus : rat * rat -> rat
  val minus : rat * rat -> rat
  val times : rat * rat -> rat
  val inverse : rat -> rat
  val toString : rat -> string
end
```

#### anonymous signature
```
structure Rat :
  sig
    type rat
    exception DivisionByZero
    val makeRat : int * int -> rat
  end
= struct (* implementation here *) end
```

### Structure
`structure`는 Class와 유사하게 구현을 정의한다. 다른점은 내부적으로 `type`을 정의할 수 있고, `signature`와 함께 정의하여 모든 것을 접근할 수 있다.

```
structure Rat : RAT = struct

type rat = int * int
exception DivisionByZero

fun gcd(0, m) = m
  | gcd(n, m) = gcd(m mod n, n)
fun makeRat (_, 0) = raise DivisionByZero
  | makeRat (x, y) = 
    if y < 0 then makeRat (~x, ~y)
    else let val g = gcd(y,x) in
      (x div g, y div g)
    end
fun plus ((x, y), (z, t)) = makeRat (x*t+z*y, y*t)
(* remaining functions ... *)
end
```

#### signature없이 structure 정의
signature 없이 structure는 정의할 수 있다. structure에 정의한 모든 것은 외부에서 접근할 수 있다.

```
structure Rat = struct end
```

#### anonymous structure
```
structure Calc = Calculator (struct (* implementation here *) end)
```

#### unique structure
`:` 대신 `:>`사용하여 unique한 structure를 정의할 수 있다.
```
structure Rat :> RAT = struct ... end
```

### 예제코드
#### 예 1
##### example-1.sml
```
signature S =
sig
  type t
  val f : t -> t
  val x : t
end

structure S1: S =
struct
  type t = int
  val x = 0
  fun f (x) = x + 1
end
```

##### 실행결과
```
- use "example-1.sml";
[opening example-1.sml]
signature S =
  sig
    type t
    val f : t -> t
    val x : t
  end
structure S1 : S
val it = () : unit
- S1.f(5);
val it = 6 : S1.t
```

#### 참고자료
- https://piazza.com/class_profile/get_resource/hpo8fqgcnhr585/hulvgokntfk6my
- http://homepages.inf.ed.ac.uk/mfourman/teaching/mlCourse/notes/sml-modules.html
- https://www.smlnj.org/doc/ML-Yacc/mlyacc008.html