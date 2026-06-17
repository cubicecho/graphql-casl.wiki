# Variable: deny

```ts
const deny: Rule;
```

Defined in: [rules.ts:47](https://github.com/vantreeseba/graphql-casl/blob/7418b40ee50342f0237dcfeb29e3254fd423a673/src/rules.ts#L47)

An always-fail [Rule](TypeAlias.Rule.md): throws `Forbidden` without invoking the resolver.
Use to block a field for every caller.
