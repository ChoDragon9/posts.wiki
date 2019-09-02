#### 1. 설치
```
$ npm i -D @typescript-eslint/eslint-plugin @typescript-eslint/parser
```

#### 2. `.eslintrc.js` 변경
```diff
  parserOptions: {
-   parser: 'babel-eslint'
+   parser: '@typescript-eslint/parser'
  },
  extends: [
+   'plugin:@typescript-eslint/recommended',
+   'prettier/@typescript-eslint',
```