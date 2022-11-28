1. `useObserver`를 생성
1. 상태 전파가 필요한 부분에서는 `notify`로 전파
1. 상태 전파 받을 부분은 `observer` 등록 후 내부 상태 변경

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