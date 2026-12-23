# Variable: accept

```ts
const accept: CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:512](https://github.com/cubicecho/graphql-casl/blob/f6665d8f5e454cede9e8cd297a750f07a6baddd7/packages/graphql-casl/src/rules.ts#L512)

An always-pass [CheckableRule](../wiki/index.Interface.CheckableRule): invokes the wrapped resolver
unconditionally. Use for public fields that need no authorization.
