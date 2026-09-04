# Variable: accept

```ts
const accept: CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:410](https://github.com/cubicecho/graphql-casl/blob/e3183f787462e8b331fd86d208bc57e6309c9e48/packages/graphql-casl/src/rules.ts#L410)

An always-pass [CheckableRule](../wiki/index.Interface.CheckableRule): invokes the wrapped resolver
unconditionally. Use for public fields that need no authorization.
