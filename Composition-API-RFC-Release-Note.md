---
title: Composition API RFC 릴리즈 노트 정리
sidebar: auto
---

::: tip
`@vue/composition-api`의 릴리즈 노트를 통해 어떤 변경 사항이 생길지 예상하기 위해 정리한 포스트입니다.
:::

## v0.4.0
- [리팩토링] 이름변경 `createComponent` => `defineComponent`
- [라이프사이클] `onUnmounted`의 호출 시점이 `destroyed`와 `deactivated` => `destroyed`로 변경 [#217](https://github.com/vuejs/composition-api/pull/217/files#diff-3749ddba11f730d062a1c8aec308f09cL37)