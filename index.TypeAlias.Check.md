# Type Alias: Check

```ts
type Check = (parent, args, context, info) => 
  | RuleResult
| Promise<RuleResult>;
```

Defined in: [packages/graphql-casl/src/rules.ts:51](https://github.com/cubicecho/graphql-casl/blob/eb06d54bb68d8b04075dbba546da61d364b28b48/packages/graphql-casl/src/rules.ts#L51)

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
