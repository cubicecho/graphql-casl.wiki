# Variable: deny

```ts
const deny: CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:274](https://github.com/cubicecho/graphql-casl/blob/212c3f55da85fc84a791eaf163b9bd1de34ff4a0/packages/graphql-casl/src/rules.ts#L274)

An always-fail [CheckableRule](../wiki/index.Interface.CheckableRule): denies with `Forbidden` without invoking
the resolver. Use to block a field for every caller.
