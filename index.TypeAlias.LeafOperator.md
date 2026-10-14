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

Defined in: [packages/graphql-casl/src/conditions.ts:26](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/conditions.ts#L26)

A mongo-query comparison operator, as CASL conditions use them.

## Remarks

A bare value (`{ status: 'live' }`) is normalized to `$eq`, so every leaf
reaching a [LeafAdapter](../wiki/index.Interface.LeafAdapter) carries an explicit operator.
