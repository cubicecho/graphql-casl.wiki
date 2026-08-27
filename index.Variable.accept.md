# Variable: accept

```ts
const accept: CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:173](https://github.com/cubicecho/graphql-casl/blob/f70ceaeee4aa6dc031316504888e797fba8bb2fc/packages/graphql-casl/src/rules.ts#L173)

An always-pass [CheckableRule](../wiki/index.Interface.CheckableRule): invokes the wrapped resolver
unconditionally. Use for public fields that need no authorization.
