```ts
export const debounceWithProps = <
  Props,
  Callback extends PropsCallback | VoidCallback,
  VoidCallback = () => void,
  PropsCallback = (props: Props) => void,
>(
  callback: Callback extends (props: Props) => void
    ? (props: Props) => void
    : () => void,
  ms = 0,
) => {
  let timer: null | ReturnType<typeof setTimeout> = null;

  return (...props: Props[]) => {
    timer && clearTimeout(timer);

    timer = setTimeout(() => {
      callback(props[0]);
    }, ms);
  };
};

debounceWithProps(() => {
  console.log("empty");
}, 100);
debounceWithProps((num: number) => {
  console.log(num);
}, 100);
debounceWithProps(({ num, str }: { num: number; str: string }) => {
  console.log(num, str);
}, 100);

// TS2345: Argument of type '(num: number, str: string) => void' is not assignable to parameter of type '(props: number) => void'
debounceWithProps((num: number, str: string) => {
  console.log(num, str);
}, 100);
```