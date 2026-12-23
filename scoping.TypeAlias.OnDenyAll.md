# Type Alias: OnDenyAll

```ts
type OnDenyAll = typeof OnDenyAll[keyof typeof OnDenyAll];
```

Defined in: [packages/graphql-casl/src/scoping.ts:23](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/scoping.ts#L23)

What [scopeArgs](../wiki/scoping.Function.scopeArgs) does when the ability permits no row at all: `OnDenyAll.Nothing` is `'nothing'`.
