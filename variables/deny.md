# Variable: deny

```ts
const deny: Rule;
```

Defined in: [rules.ts:47](https://github.com/vantreeseba/graphql-casl/blob/8589d9f7c9abc8e610c9309ad100609e5f694951/src/rules.ts#L47)

An always-fail [Rule](../type-aliases/Rule.md): throws `Forbidden` without invoking the resolver.
Use to block a field for every caller.
