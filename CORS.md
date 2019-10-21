### 글의 목적
Cross-Origin Resource Sharing! 앞 글자만 따서 CORS라고 부른다. 내 경험상 CORS는 서로 다른 도메인을 사용하는 클라이언트와 API 서버가 통신할 때 발생하는 첫번째 현상이다.

최근에는 HTTP Cache를 사용할 일이 생겼는 데, Cache를 사용하면서 CORS에 대한 지식을 새롭게 알게되었다. 그래서 CORS와 HTTP Cache를 처리하는 방법에 대한 내용을 정리했다.

### CORS란
CORS는 다른 도메인을 사용하는 클라이언트가 서버에게 요청할 때 발생하는 보안 매커니즘이다. 클라이언트가 다른 도메인의 서버에 요청하면 **Cross-Origin HTTP 요청**에 의해 요청하게 된다. **Cross-Origin HTTP 요청**는 CORS의 매커니즘으로 동작된다. 

서버에서는 다른 도메인을 사용하는 클라이언트의 요청이 왔을 때 허용할 지 거부할 지 설정한다. 허용/거부에 대한 설정은 HTTP Header 중 **Access-Control-Allow-Origin**을 통해서 한다.

**Access-Control-Allow-Origin**에 허용할 도메인을 명시하거나 모든 도메인을 허용할 수 있는 와일드 카드(*)를 작성하기도 한다.

#### [예제] Access-Control-Allow-Origin 사용전 현상
> 클라이언트(http://localhost:3000), 서버(http://localhost:4000)

##### HTTP 요청
```js
fetch('http://localhost:4000')
```

##### Chrome 개발자 도구 > Console
Access to fetch at 'http://localhost:4000/' from origin 'http://localhost:3000' has been blocked by CORS policy: No 'Access-Control-Allow-Origin' header is present on the requested resource. If an opaque response serves your needs, set the request's mode to 'no-cors' to fetch the resource with CORS disabled.

#### [예제] Access-Control-Allow-Origin 사용후 현상
##### HTTP 요청
```js
fetch('http://localhost:4000')
```

##### Chrome 개발자 도구 > Network > Response Headers
```
Access-Control-Allow-Origin: *
Content-Length: 12
Content-Type: text/html; charset=utf-8
Date: Mon, 21 Oct 2019 21:56:47 GMT
ETag: W/"c-Lve95gjOVATpfV8EL5X4nxwjKHE"
X-Powered-By: Express
```