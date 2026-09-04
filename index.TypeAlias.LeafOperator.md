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

Defined in: [packages/graphql-casl/src/conditions.ts:24](https://github.com/cubicecho/graphql-casl/blob/d005822ac764564437f453e4fffa5375d40a30f6/packages/graphql-casl/src/conditions.ts#L24)

A mongo-query comparison operator, as CASL conditions use them.

A bare value (`{ status: 'live' }`) is normalized to `$eq`, so every leaf
reaching a [LeafAdapter](../wiki/index.Interface.LeafAdapter) carries an explicit operator.
