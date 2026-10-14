# Type Alias: OnDenyAll

```ts
type OnDenyAll = typeof OnDenyAll[keyof typeof OnDenyAll];
```

Defined in: [packages/graphql-casl/src/scoping.ts:50](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/scoping.ts#L50)

What [scopeArgs](../wiki/scoping.Function.scopeArgs) does when the ability permits no row at all. The
object names each choice: `onDenyAll: OnDenyAll.Nothing`.
