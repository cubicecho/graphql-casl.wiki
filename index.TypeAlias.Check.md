# Type Alias: Check

```ts
type Check = (parent, args, context, info) => 
  | RuleResult
| Promise<RuleResult>;
```

Defined in: [packages/graphql-casl/src/rules.ts:51](https://github.com/cubicecho/graphql-casl/blob/ac2ca872c60e4bbf7f6e70c208bc9c87ffb87f5a/packages/graphql-casl/src/rules.ts#L51)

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
