### 소개
> Standard ML(SML; "Standard Meta Language")

Standard ML는 모듈식, 함수형 프로그래밍 언어이고, 컴파일 타임에 타입 체크와 타입 유추를 한다.

#### 모듈식 프로그래밍
> https://en.wikipedia.org/wiki/Modular_programming

모듈식 프로그래밍은 프로그램 기능을 독립적이고 상호 교환 가능한 모듈로 분리하는 것을 강조하는 소프트웨어 설계 기법이다. 각 모듈에는 원하는 기능의 한 측면만 실행하는 데 필요한 모든 것이 포함된다.

### 개발 환경 설치
#### Step 1. 인스톨러 패키지 다운로드
1. [Standard ML of New Jersey](http://www.smlnj.org/)에 접속한다.
2. Downloads 링크를 클릭한다.
3. Software Links 링크를 클릭한다.
4. PC의 OS에 맞게 패키지를 설치한다.

#### Step 2. Mac OS 환경변수 추가
패키지가 설치되면 `/usr/local/smlnj`로 설치된다. 해당 폴더에 있는 `bin` 폴더를 환경변수에 추가한다.

1. 터미널에서 환경변수를 추가한다.

```bash
$ vi ~/.bash_profile
```

2. 환경변수 추가 후 `sml` 명령어로 확인한다.

```bash
$ sml
Standard ML of New Jersey (64-bit) v110.96 [built: Fri Dec 13 14:59:34 2019]
-
```

3. Control-D 단축키로 종료한다.

```bash
$ sml
Standard ML of New Jersey (64-bit) v110.96 [built: Fri Dec 13 14:59:34 2019]
- ^D
$ sml
```

### 개발 환경 사용 방법
> http://www.smlnj.org/doc/interact.html

> http://www.smlnj.org/doc/FAQ/usage.html#loadFile

#### 코드 작성 후 실행
코드 작성 후 세미 콜론을 작성하면 실행된다. 아래는 `1 + 2;`를 입력한 결과이다.

```bash
Standard ML of New Jersey (64-bit) v110.96 [built: Fri Dec 13 14:59:34 2019]
- 1 + 2;
val it = 3 : int
```

#### 다중 라인 작성 후 실행
한 줄 작성한 뒤 `Enter`를 하면 `=`으로 표기된다. 맞찬 가지로 코드 입력 후 세미콜론으로 실행할 수 있다.

> SML의 변수 선언은 `val`로 한다.

```
- val x = 1
= val y = 2;
val x = 1 : int
val y = 2 : int
```

#### 파일 실행
파일은 `use "<Path>"` 형태로 사용된다. 현재 폴더를 기준으로 파일 경로를 찾는다.

##### sum.sml 파일
```
val x = 1 + 2
```

##### sum.sml 실행
```
$ sml
Standard ML of New Jersey (64-bit) v110.96 [built: Fri Dec 13 14:59:34 2019]
- use "./sum.sml";
[opening ./sum.sml]
val x = 3 : int
val it = () : unit
```

### 문법
#### 주석
SML은 주석의 시작은 `(*`로 하고, 끝은 `*)` 이렇게 한다.

#### 숫자
```
val rent = 1200
val phone_no = 5551337
val pi = 3.14159
val negative_number = ~15 (* 음수는 ~를 붙여 사용한다. *)
```

#### 타입 선언
타입을 추가하고 싶다면 타입을 선언할 수 있다. 하지만 SML은 자동으로 타입을 유추하기 때문에 불필요한 작업이다.

```
val diameter = 7926 : int
val e = 2.718 : real
val name = "Bobby" : string
```

#### `::` operator
단일 값을 리스트 첫번째에 추가한다. Lisp에서는 **the cons operator**로 불린다.

```
val numbers = [1, 2, 3]
val more_numbers = 4 :: numbers; (* [4, 1, 2, 3] *)
```

##### cons operator
> https://en.m.wikipedia.org/wiki/Cons

두 인자를 병합하여 리스트로 만든다. 인자는 값이나 포인터가 될 수 있다.

#### NIL
Not In List의 약자로 List 자료구조의 빈 상태를 나타낸다.

#### raise
예외 발생시 처리될 값을 정의한다.

### 참고자료
- https://learnxinyminutes.com/docs/standard-ml/
- https://en.wikipedia.org/wiki/Standard_ML