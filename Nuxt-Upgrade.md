### v2.9.2
#### Server 종료
`2.8.0` => `2.9.2` 버전 업그레이드 후 SPA 모드는 커멘드 옵션으로 변경되었다. 개발 단계 서버 실행 시, `nuxt --spa`로 실행해야 한다.

#### Decorator에러 발생
nuxt.config.ts를 정상적으로 사용하기 위해서는 `@nuxt/typescript-runtime` 모듈을 설치해야 한다.
nuxt.config.ts에는 TypeScript를 사용하도록 설정하는 파일이 있다. 그렇기 때문에 Runtime 설정도 필요하다.

설치 후에는 `scripts`에 `nuxt`로 사용했던 명령어를 `nuxt-ts`로 변경이 필요하다.