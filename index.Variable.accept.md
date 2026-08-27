# Variable: accept

```ts
const accept: CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:173](https://github.com/cubicecho/graphql-casl/blob/ac2ca872c60e4bbf7f6e70c208bc9c87ffb87f5a/packages/graphql-casl/src/rules.ts#L173)

An always-pass [CheckableRule](../wiki/index.Interface.CheckableRule): invokes the wrapped resolver
unconditionally. Use for public fields that need no authorization.
