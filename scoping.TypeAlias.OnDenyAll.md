# Type Alias: OnDenyAll

```ts
type OnDenyAll = typeof OnDenyAll[keyof typeof OnDenyAll];
```

Defined in: [packages/graphql-casl/src/scoping.ts:50](https://github.com/cubicecho/graphql-casl/blob/f6665d8f5e454cede9e8cd297a750f07a6baddd7/packages/graphql-casl/src/scoping.ts#L50)

What [scopeArgs](../wiki/scoping.Function.scopeArgs) does when the ability permits no row at all. The
object names each choice: `onDenyAll: OnDenyAll.Nothing`.
