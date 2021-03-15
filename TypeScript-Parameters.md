함수 인자 추론.
```ts
type Action = (num: number) => void;


function userRequest<Func extends (...args: any[]) => any>(action: Func) {

    const request: (...param: Parameters<Func>) => void = (...param) => {
        
    }

    return request;
}

declare const action: Action;
const req = userRequest(action);

req("1");
req(1);

```