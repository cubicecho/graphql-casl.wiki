# Variable: deny

```ts
const deny: CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:179](https://github.com/cubicecho/graphql-casl/blob/ac2ca872c60e4bbf7f6e70c208bc9c87ffb87f5a/packages/graphql-casl/src/rules.ts#L179)

An always-fail [CheckableRule](../wiki/index.Interface.CheckableRule): denies with `Forbidden` without invoking
the resolver. Use to block a field for every caller.
