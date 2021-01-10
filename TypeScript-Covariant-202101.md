### 단어 해석
- 공변성(Covariant)
- 반공변성(Contravariant)

#### 분리
- variant: 변종, 이형
- co- (prefix): 함께, 같이
  - joint, together, with이라는 의미
  - [출처](https://dictionary.cambridge.org/ko/%EC%82%AC%EC%A0%84/%EC%98%81%EC%96%B4/co)
- contra- (prefix): 반대
  - against, opposite라는 의미
  - [출처](https://dictionary.cambridge.org/ko/%EC%82%AC%EC%A0%84/%EC%98%81%EC%96%B4/contra)

#### 변성
> [출처](https://wooooooak.github.io/kotlin/2020/02/27/%EB%B3%80%EC%84%B1(in,-out)%EC%9D%B4%ED%95%B4%ED%95%98%EA%B8%B0-1%ED%8E%B8/)

타입 시스템에서는 변성이라는 개념이 있다. `List<String>`와 `List<Any>`와 같이 기저 타입(`List`)가 같고, 타입 인자(`String`, `Any`)가 다른 여러 타입이 어떤 관계가 있는지 설명하는 개념이다.

### 기호 표기법
> [출처](https://edykim.com/ko/post/what-is-coercion-and-anticommunism/)

- `A ≼ B`: A는 B의 서브타입
- `A → B`: A타입의 인자를 받아서 B타입을 반환하는 함수 타입
- `x : A`: x는 A 타입을 가짐

### 함수의 인수가 반공변성라는 증명
> [출처](https://gist.github.com/ikhoon/9726c56ea2bd2785eb47a97e568d0327)

### infer
> [출처](https://heropy.blog/2020/01/27/typescript/)
- 일반적인 공변성 위치에서는 유니언 타입으로 추론
- 함수 인수인 반공변성 위치에서는 인터섹션 타입으로 추론

함수의 인수가 반공변성이라는 증명은 있는 데, infer는 왜 인터섹션 타입으로 추론하는가??

- [Type inference in conditional types #21496](https://github.com/microsoft/TypeScript/pull/21496)

### Covariant와 Union type, Contravariant와 Intersaction type
> https://arxiv.org/pdf/1809.01427.pdf