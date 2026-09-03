# Variable: accept

```ts
const accept: CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:268](https://github.com/cubicecho/graphql-casl/blob/3d20ddc89b2beef35d047a183813e20ddff73580/packages/graphql-casl/src/rules.ts#L268)

An always-pass [CheckableRule](../wiki/index.Interface.CheckableRule): invokes the wrapped resolver
unconditionally. Use for public fields that need no authorization.
