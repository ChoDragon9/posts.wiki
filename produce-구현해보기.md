### 글의 목적
[ImmerJs](https://immerjs.github.io/immer/docs/introduction)의 `produce` 함수를 코드리뷰에서 우연히 봤다. 심플한 API로 영속 자료 구조를 구현할 수 있는 게 놀라웠다. 

ImmerJs에서는 상태 변경에 필요한 API를 제공하지 않는 다. `produce(state, recipeFunction)` 형태로 사용하면 변경된 상태를 전달해준다.

이 계기로 `produce` 내부 로직이 궁금하고, 구현해보고 싶은 욕심에 ImmerJs의 코드를 분석하고, 간단한 produce 함수를 만들어봤다.

#### ImmerJs의 원리
