```ts
export const debounceWithProps = <
  Props,
  Callback extends PropsCallback | VoidCallback,
  VoidCallback = () => void,
  PropsCallback = (...props: Props[]) => void,
>(
  callback: Callback extends (...props: Props[]) => void
    ? (...props: Props[]) => void
    : () => void,
  ms = 0,
) => {
  let timer: null | ReturnType<typeof setTimeout> = null;

  return (...props: Props[]) => {
    timer && clearTimeout(timer);

    timer = setTimeout(() => {
      callback(...props);
    }, ms);
  };
};
```