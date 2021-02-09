#### 함수 컴포넌트
JavaScript 함수이기 때문에 말 그래도 "함수 컴포넌트"라고 명명한다.

```jsx
function Welcome(props) {
  return <h1>Hello, {props.name}</h1>;
}

<Welcome name="Sara" />
```

#### 클래스 컴포넌트
```jsx
class Welcome extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}</h1>;
  }
}

<Welcome name="Sara" />
```

#### React.Component
#### propTypes?
#### react-router-dom은 무엇?