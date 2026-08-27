# Variable: deny

```ts
const deny: CheckableRule;
```

Defined in: [packages/graphql-casl/src/rules.ts:179](https://github.com/cubicecho/graphql-casl/blob/c8eeb61f82b06eebeb162169e2fe83a1ef159805/packages/graphql-casl/src/rules.ts#L179)

An always-fail [CheckableRule](../wiki/index.Interface.CheckableRule): denies with `Forbidden` without invoking
the resolver. Use to block a field for every caller.
