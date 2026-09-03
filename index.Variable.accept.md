# Variable: accept

```ts
const accept: CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:182](https://github.com/cubicecho/graphql-casl/blob/a639fbc584d7feba900c9a13aad41f287985b5b6/packages/graphql-casl/src/rules.ts#L182)

An always-pass [CheckableRule](../wiki/index.Interface.CheckableRule): invokes the wrapped resolver
unconditionally. Use for public fields that need no authorization.
