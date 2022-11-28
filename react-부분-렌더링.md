1. `useState` 대신 `useObserver`를 생성
1. `setState`했던 부분은 `notify`로 전파
1. `state`를 사용했던 부분은 `observe`로 상태 전파 받은 뒤 내부의 `useState`를 변경

#### useObserver
```ts
import { useCallback, useMemo } from "react";

export type Observer<T> = (payload: T) => void;
export type Observe<T> = (observer: Observer<T>) => () => void;

export const useObserver = <T>() => {
  const observers: Set<Observer<T>> = useMemo(() => new Set(), []);
  const observe = useCallback((observer: Observer<T>) => {
    observers.add(observer);

    return () => {
      observers.delete(observer);
    };
  }, []);
  const notify = useCallback((payload: T) => {
    observers.forEach((observer) => observer(payload));
  }, []);

  return {
    observe,
    notify,
  };
};
```