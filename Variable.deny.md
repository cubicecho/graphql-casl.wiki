# Variable: deny

```ts
const deny: Rule;
```

Defined in: [rules.ts:47](https://github.com/vantreeseba/graphql-casl/blob/7d92ab7c83fb0ebd1f22b7beec537d11865944d6/src/rules.ts#L47)

An always-fail [Rule](TypeAlias.Rule.md): throws `Forbidden` without invoking the resolver.
Use to block a field for every caller.
