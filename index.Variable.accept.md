# Variable: accept

```ts
const accept: CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:512](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/rules.ts#L512)

An always-pass [CheckableRule](../wiki/index.Interface.CheckableRule): invokes the wrapped resolver
unconditionally. Use for public fields that need no authorization.
