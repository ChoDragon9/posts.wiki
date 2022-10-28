```ts
type ExcludeString<
  S extends string,
  Exclude extends string,
> = S extends `${Exclude}${string | ""}` ? "" : S;

type Split<
  S extends string,
  D extends string,
  Exclude extends string,
> = S extends ""
  ? []
  : S extends `${infer T}${D}${infer U}`
  ? [`${ExcludeString<T, Exclude>}`, ...Split<U, D, Exclude>]
  : [`${ExcludeString<S, Exclude>}`];

type Join<S extends string[], D extends string> = S extends [
  infer Head,
  ...infer Tail,
]
  ? `${Head extends string ? Head : ""}${D}${Join<
      Tail extends string[] ? Tail : [],
      D
    >}`
  : "";

type TrimRight<T extends string> = T extends `${infer R} `
  ? `${TrimRight<R>}`
  : T;

export type ExcludeClass<S extends string, Exclude extends string> = TrimRight<
  Join<Split<S, " ", Exclude>, " ">
>;

// h-10 w-10
type FilteredClassName = ExcludeClass<"h-10 w-10 fill-black", "fill">;

```