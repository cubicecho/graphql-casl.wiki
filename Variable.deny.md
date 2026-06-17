# Variable: deny

```ts
const deny: Rule;
```

Defined in: [rules.ts:47](https://github.com/vantreeseba/graphql-casl/blob/ad3092198c1a38d0afdeda0658a49f92579fa812/src/rules.ts#L47)

An always-fail [Rule](../wiki/TypeAlias.Rule): throws `Forbidden` without invoking the resolver.
Use to block a field for every caller.
