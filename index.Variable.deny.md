# Variable: deny

```ts
const deny: CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:416](https://github.com/cubicecho/graphql-casl/blob/eff66202c6c35f55140c7d5a92246029907d9437/packages/graphql-casl/src/rules.ts#L416)

An always-fail [CheckableRule](../wiki/index.Interface.CheckableRule): denies with `Forbidden` without invoking
the resolver. Use to block a field for every caller.
