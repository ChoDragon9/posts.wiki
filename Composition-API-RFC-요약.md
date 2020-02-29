---
title: Composition API RFC 요약
sidebar: auto
---

::: tip
[Composition API RFC 번역](/blog/composition-api-rfc/)에 작성된 내용 요약입니다.
:::

## Composition API란
컴포넌트 로직을 유연하게 구성할 수 있는 부가적인 함수기반 API 세트입니다.

## 동기 부여
### 로직 재사용 & 코드 구성
- 복잡한 컴포넌트는 기능이 증가함에 따라 추론하기 더 어려워짐
  - 특히 개발자 본인이 작성하지 않은 코드를 읽을 때 발생 
- 여러 컴포넌트간에 논리를 추출하고 재사용하기 위한 깨끗하고 비용이 들지 않는 매커니즘이 없음
- Composition API는 특정 기능을 처리하는 함수로 구성 가능
- 컴포넌트 간에 또는 외부 컴포넌트 사이의 논리를 추출하고 재사용하는 것이 더 간단함

### 더 좋은 타입 추론
- 현재의 Vue는 `this` 컨텍스트를 의존하기 때문에 TypeScript와의 통합이 힘듬
- TypeScript 클래스로 제작할 수 있는 라이브러리인 `vue-class-component`를 사용해도 불안정한 제안 단계인 2단계의 데코레이터를 의존해야함
- Composition API는 대부분 자연스럽게 친숙한 일반 변수와 함수를 사용함
- 메뉴얼 타입 힌트가 거의 필요없는 완전한 타입 추론을 사용 가능