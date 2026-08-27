# Variable: accept

```ts
const accept: CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:173](https://github.com/cubicecho/graphql-casl/blob/1b0e9fc68748305667a8151ab347d30f737eae72/packages/graphql-casl/src/rules.ts#L173)

An always-pass [CheckableRule](../wiki/index.Interface.CheckableRule): invokes the wrapped resolver
unconditionally. Use for public fields that need no authorization.
