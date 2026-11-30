# Variable: accept

```ts
const accept: CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:512](https://github.com/cubicecho/graphql-casl/blob/65986115dd8e28ef72fa584513b19f78421884c6/packages/graphql-casl/src/rules.ts#L512)

An always-pass [CheckableRule](../wiki/index.Interface.CheckableRule): invokes the wrapped resolver
unconditionally. Use for public fields that need no authorization.
