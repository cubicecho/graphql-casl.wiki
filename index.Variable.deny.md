# Variable: deny

```ts
const deny: CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:518](https://github.com/cubicecho/graphql-casl/blob/65986115dd8e28ef72fa584513b19f78421884c6/packages/graphql-casl/src/rules.ts#L518)

An always-fail [CheckableRule](../wiki/index.Interface.CheckableRule): denies with `Forbidden` without invoking
the resolver. Use to block a field for every caller.
