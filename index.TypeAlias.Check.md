# Type Alias: Check

```ts
type Check = (parent, args, context, info) => 
  | RuleResult
| Promise<RuleResult>;
```

Defined in: [packages/graphql-casl/src/rules.ts:66](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/rules.ts#L66)

The predicate behind a [CheckableRule](../wiki/index.Interface.CheckableRule): the standard resolver arguments
*without* `resolve`, answering "may this field be resolved?".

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

## Remarks

Because it cannot call the resolver, a check can be evaluated speculatively —
which is what lets [CheckableRule](../wiki/index.Interface.CheckableRule)s be combined.
