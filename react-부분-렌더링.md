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

#### 상태전파 우선순위 조정 기능 추가
- Context API 단점을 보완하기 위해 만듬
```ts
import { useCallback, useMemo, startTransition } from "react";

export type Observer<T> = (payload: T) => void;
export type Observe<T> = (observer: Observer<T>) => () => void;

export const useObserver = <T>() => {
  const observers: Set<Observer<T>> = useMemo(() => new Set(), []);
  const priorityObservers: Set<Observer<T>> = useMemo(() => new Set(), []);

  const observe = useCallback((observer: Observer<T>) => {
    observers.add(observer);

    return () => {
      observers.delete(observer);
    };
  }, []);
  const observePriority = useCallback((observer: Observer<T>) => {
    priorityObservers.add(observer);

    return () => {
      priorityObservers.delete(observer);
    };
  }, []);

  const notify = useCallback((payload: T) => {
    priorityObservers.forEach((observer) => {
      observer(payload);
    });

    observers.forEach((observer) => {
      startTransition(() => {
        observer(payload);
      });
    });
  }, []);

  return {
    observe,
    observePriority,
    notify,
  };
};
```

#### useObserverState
```ts
type UseObserverStateProps<T, U> = {
  observe: Observe<T>;
  mapper: (state: T) => U;
  deps?: unknown[];
  initState?: T;
};
export const useObserverState = <T, U>({
  observe,
  mapper,
  deps,
  initState,
}: UseObserverStateProps<T, U>) => {
  const [state, setState] = useState<U>();

  useLayoutEffect(() => {
    if (initState) {
      setState(mapper(initState));
    }
    return observe((state) => {
      setState(mapper(state));
    });
  }, deps);

  return state;
};
```