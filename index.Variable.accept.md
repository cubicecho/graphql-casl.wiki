# Variable: accept

```ts
const accept: CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:173](https://github.com/cubicecho/graphql-casl/blob/eae739a1e708528fea7126208cd89f272d7d417d/packages/graphql-casl/src/rules.ts#L173)

An always-pass [CheckableRule](../wiki/index.Interface.CheckableRule): invokes the wrapped resolver
unconditionally. Use for public fields that need no authorization.
