# Variable: deny

```ts
const deny: Rule;
```

Defined in: [rules.ts:47](https://github.com/vantreeseba/graphql-casl/blob/260d2dd6fa3985c005c9e399a2a25f3998dd8f83/src/rules.ts#L47)

An always-fail [Rule](../wiki/TypeAlias.Rule): throws `Forbidden` without invoking the resolver.
Use to block a field for every caller.
