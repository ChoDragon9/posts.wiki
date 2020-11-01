### name
- 이름은 214자 이하
- scope가 지정된 패키지의 이름은 점 또는 밑줄로 시작할 수 있다.
  - scope 없이는 허용되지 않는다.
- 대문자가 없어야 한다.
- 이름은 URL의 일부, 명령줄의 인수 및 폴더 이름이 되므로 이름은 URL에 안전하지 않는 문자가 포함될 수 없다.
- Node 모듈의 코어와 같은 이름을 사용하면 안된다.
- 이름에 `js`또는 `node`를 넣으면 안된다. `engines`에 표시를 한다.

### version
버전은 npm과 함께 번들로 제공되는 [node-semver](https://github.com/npm/node-semver)로 구문 분석할 수 있어야 한다.

### description
프로젝트의 설명을 문자열로 작성한다. `npm search`로 패키지를 찾을 수 있다.

### keyword
프로젝트의 키워드를 문자열의 배열로 작성한다. `npm search`로 패키지를 찾을 수 있다.

### homepage
프로젝트의 URL을 작성한다.

### bugs
프로젝트의 이슈 트래커에 대한 URL 및 이슈를 보고해야 하는 이메일 주소를 작성한다.

URL만 작성 가능하다. URL이 제공되면 `npm bugs` 명령어로 URL로 이동할 수 있다.

```json
{
  "url" : "https://github.com/owner/project/issues",
  "email" : "project@hostname.com"
}
``` 

### license
패키지에 대한 라이센스를 지정한다. 이상적으로는 [OSI](https://opensource.org/licenses/alphabetical 승인을 받은 것을 선택해야 한다.

### author, contributors
`author`은 한명만 작성한다. `contributors`는 배열로 여려명을 작성한다.
정보는 `name`, `email`, `url`을 작성한다.

```json
{
  "name" : "Barney Rubble",
  "email" : "b@rubble.com",
  "url" : "http://barnyrubble.tumblr.com/"
}
```