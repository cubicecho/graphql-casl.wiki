# Type Alias: Check

```ts
type Check = (parent, args, context, info) => 
  | RuleResult
| Promise<RuleResult>;
```

Defined in: [packages/graphql-casl/src/rules.ts:62](https://github.com/cubicecho/graphql-casl/blob/eff66202c6c35f55140c7d5a92246029907d9437/packages/graphql-casl/src/rules.ts#L62)

The predicate behind a [CheckableRule](../wiki/index.Interface.CheckableRule): the standard resolver arguments
*without* `resolve`, answering "may this field be resolved?".

Because it cannot call the resolver, a check can be evaluated speculatively —
which is what lets [CheckableRule](../wiki/index.Interface.CheckableRule)s be combined.

## Parameters

### parent

`unknown`

### args

`unknown`

### context

`any`

### info

`GraphQLResolveInfo`

## Returns

  \| [`RuleResult`](../wiki/index.TypeAlias.RuleResult)
  \| `Promise`\<[`RuleResult`](../wiki/index.TypeAlias.RuleResult)\>
