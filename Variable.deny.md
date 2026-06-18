# Variable: deny

```ts
const deny: Rule;
```

Defined in: [rules.ts:47](https://github.com/vantreeseba/graphql-casl/blob/6e1b7458c6d6224f3c2fd32bf203d5688e5e0f5a/src/rules.ts#L47)

An always-fail [Rule](../wiki/TypeAlias.Rule): throws `Forbidden` without invoking the resolver.
Use to block a field for every caller.
