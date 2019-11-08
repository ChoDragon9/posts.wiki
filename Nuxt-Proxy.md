> nuxt.config.ts 설정 값

#### https Proxy 설정
> 인증서 발급: https://blog.lael.be/post/7147

```ts
{
  modules: ['@nuxtjs/proxy'],
  proxy: process.env.PROXY
    ? {
        '/api': {
          target: {
            host: 'toroscloud-api-sandbox.kakao.com',
            protocol: 'https:',
            port: 443
          },
          secure: false,
          changeOrigin: true,
          logLevel: 'info'
        }
      }
    : [],
  server: process.env.PROXY
    ? {
        https: {
          key: fs.readFileSync(path.resolve(__dirname, 'localhost.key')),
          cert: fs.readFileSync(path.resolve(__dirname, 'localhost.crt'))
        }
      }
    : {}
}
```