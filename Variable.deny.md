# Variable: deny

```ts
const deny: Rule;
```

Defined in: [rules.ts:47](https://github.com/vantreeseba/graphql-casl/blob/9516676a12fa4b5e9757f518dc6a2965e4a09585/src/rules.ts#L47)

An always-fail [Rule](../wiki/TypeAlias.Rule): throws `Forbidden` without invoking the resolver.
Use to block a field for every caller.
