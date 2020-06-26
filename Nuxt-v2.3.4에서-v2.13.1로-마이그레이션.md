### nuxt 버전별 변경 사항
#### 2.6.0
##### Migration Guide
This version is addressing most of the problems of 2.5 and is without any breaking changes. For most of the users, a normal version upgrade would be enough. However, reading this guide can help to have a smooth upgrade.

##### Core-js
Since core-js@2 and core-js@3 are both supported from babel 7.4.0

```js
// nuxt.config.js
export default {
  build: {
    babel: {
      presets({ isServer }) {
        return [
          [
            require.resolve('@nuxt/babel-preset-app'),
            // require.resolve('@nuxt/babel-preset-app-edge'), // For nuxt-edge users
            {
              buildTarget: isServer ? 'server' : 'client',
              corejs: { version: 3 }
            }
          ]
        ]
      }
    }
  }
}
```

#### 2.4.0
- plugin modes and file extensions: 플러그인 추가 시,  `name.server.js`, `name.client.js` 형태로 추가하면 ssr를 분기할 수 있음.
- Aliases for `nuxt-link` and `nuxt-child` (`n-link` and `n-child`) are available
- VueMetas `headAttrs` are now supported


### 마이그레이션 과정