# Variable: deny

```ts
const deny: CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:179](https://github.com/cubicecho/graphql-casl/blob/71d46b3bf6df6700a13fdf2cbef296b182c73e6a/packages/graphql-casl/src/rules.ts#L179)

An always-fail [CheckableRule](../wiki/index.Interface.CheckableRule): denies with `Forbidden` without invoking
the resolver. Use to block a field for every caller.
