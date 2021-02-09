#### 개요
- 계층 변화 없이 상태 관련 로직을 재사용할 수 있도록 도와줌
- 로직에 기반을둔 작은 함수로 컴포넌트를 나눌 수 있음

#### State Hook 
```jsx
function Example() {
  const [count, setCount] = useState(0)

  return (
    <div>
      <p>{count}</p>
      <button onClick={() => setCount(count + 1)}>
        Click me
      </button>
    </div>
  )
}
```

#### Effect Hook
React Class의 `componentDidMount`, `componentDidUpdate`, `componentWillUnmount`와 같은 목적으로 `useEffect`를 제공한다.

```jsx
function Example() {
  const [count, setCount] = useState(0);
  const [title, setTitle] = useState('');

  useEffect(() => {
    setTitle(`You Clicked ${count} times`)
  });

  function onClickButton() {
    setCount(count + 1)
  }

  return (
    <div>
      <p>{title}</p>
      <button onClick={onClickButton}>
        Click me
      </button>
    </div>
  )
}
```