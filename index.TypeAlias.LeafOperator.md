# Type Alias: LeafOperator

```ts
type LeafOperator = 
  | "$eq"
  | "$ne"
  | "$in"
  | "$nin"
  | "$gt"
  | "$gte"
  | "$lt"
  | "$lte"
  | "$exists"
  | "$regex"
  | "$all"
  | "$size"
  | "$elemMatch";
```

Defined in: [packages/graphql-casl/src/conditions.ts:26](https://github.com/cubicecho/graphql-casl/blob/65986115dd8e28ef72fa584513b19f78421884c6/packages/graphql-casl/src/conditions.ts#L26)

A mongo-query comparison operator, as CASL conditions use them.

## Remarks

A bare value (`{ status: 'live' }`) is normalized to `$eq`, so every leaf
reaching a [LeafAdapter](../wiki/index.Interface.LeafAdapter) carries an explicit operator.
