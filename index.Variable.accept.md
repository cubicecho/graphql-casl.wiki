# Variable: accept

```ts
const accept: CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:268](https://github.com/cubicecho/graphql-casl/blob/efd55fbff7d7bbfc2f39708c54a4b8b6ff132aa2/packages/graphql-casl/src/rules.ts#L268)

An always-pass [CheckableRule](../wiki/index.Interface.CheckableRule): invokes the wrapped resolver
unconditionally. Use for public fields that need no authorization.
