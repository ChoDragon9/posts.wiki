```ts
enum KeyEnum {
    A = 'A',
    B = 'B',
}

enum ValueAEnum {
    A1 = 'A1',
    A2 = 'A2',
}

enum ValueBEnum {
    B1 = 'B1',
    B2 = 'B2',
}

interface Base<Key, Value> {
    key: Key;
    value: Value;
}

type ItemA = Base<KeyEnum.A, ValueAEnum[]>
type ItemB = Base<KeyEnum.B, ValueBEnum[]>

interface ItemMap {
    [KeyEnum.A]: ItemA,
    [KeyEnum.B]: ItemB,
}

type Item = ItemMap extends { [key in KeyEnum]: (infer Value)} ? Value : never;

type Create = <
    T extends keyof ItemMap,
    V extends ItemMap[T]['value'],
>(key: T, value: V) => Base<T, V>;

const createItem: Create = (key, value) => ({key, value});

const itemA: Item = createItem(KeyEnum.A, [ValueAEnum.A1]);
const itemB: Item = createItem(KeyEnum.B, [ValueBEnum.B1]);
```