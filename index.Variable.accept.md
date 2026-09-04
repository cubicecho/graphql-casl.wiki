# Variable: accept

```ts
const accept: CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:410](https://github.com/cubicecho/graphql-casl/blob/de41722187f9305f10bc7dd79c22f0365a379ad0/packages/graphql-casl/src/rules.ts#L410)

An always-pass [CheckableRule](../wiki/index.Interface.CheckableRule): invokes the wrapped resolver
unconditionally. Use for public fields that need no authorization.
