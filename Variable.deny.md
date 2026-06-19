# Variable: deny

```ts
const deny: Rule;
```

Defined in: [rules.ts:47](https://github.com/vantreeseba/graphql-casl/blob/732e4f05ffe619f23dbd31418bb136547fac4a8b/packages/graphql-casl/src/rules.ts#L47)

An always-fail [Rule](../wiki/TypeAlias.Rule): throws `Forbidden` without invoking the resolver.
Use to block a field for every caller.
