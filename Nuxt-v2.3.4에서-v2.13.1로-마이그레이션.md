### nuxt 버전별 변경 사항
> https://nuxtjs.org/guide/release-notes

### 마이그레이션 과정 
```
2.3.4 => 2.13.1
```

1. `package.json` 파일내에 `nuxt` 패키지 버전 변경
2. `package-lock.json` 제거
3. `node_modules` 제거
4. `npm install`
5. `npm outdated`

> [2020.06.26] 이 과정으로 하니 바로 완료되었음.

#### 기능 변경 사항
- CSS 파일 내에 `@import`는 `~assets`과 사용할 수 있음
  - https://github.com/nuxt/nuxt.js/pull/6987
- 2.12 부터 `fetch`는 모든 Vue Components에서 사용 가능
  - `fetch(context)`는 deprecated됨
  - https://nuxtjs.org/api/pages-fetch#nuxt-gt-2-12
- components 폴더내에서 `asyncData` 사용할 수 없음
  - https://nuxtjs.org/guide/directory-structure#the-components-directory
- 2.13 부터 crawler 가 설치됨
  - https://nuxtjs.org/guide/routing#dynamic-routes