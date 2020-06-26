### nuxt 버전별 변경 사항
> https://nuxtjs.org/guide/release-notes

### 마이그레이션 과정
```
1. 2.3.4 => 2.6.0
2. 2.6.0 => 2.7.0
3. 2.7.0 => 2.8.0
4. 2.8.0 => 2.9.0
5. 2.9.0 => 2.10.0
6. 2.9.0 => 2.10.0
7. 2.10.0 => 2.12.0
8. 2.12.0 => 2.13.1
```

1. `package.json` 파일내에 `nuxt` 패키지 버전 변경
2. `package-lock.json` 제거
3. `node_modules` 제거
4. `npm install`
5. `npm outdated`

#### 기능 변경 사항
- components 폴더내에서 `asyncData` 사용할 수 없음
  - https://nuxtjs.org/guide/directory-structure#the-components-directory
- 2.13 부터 crawler 가 설치됨
  - https://nuxtjs.org/guide/routing#dynamic-routes
- 2.12 부터 `fetch`는 모든 Vue Components에서 사용 가능
  - `fetch(context)`는 deprecated됨
  - https://nuxtjs.org/api/pages-fetch#nuxt-gt-2-12