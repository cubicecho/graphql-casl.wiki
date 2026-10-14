# Type Alias: AccessibleFilter\<T\>

```ts
type AccessibleFilter<T> = 
  | MongoQuery<T>
  | {
  $or: AccessibleFilter<T>[];
}
  | {
  $and: AccessibleFilter<T>[];
}
  | {
  $nor: AccessibleFilter<T>[];
};
```

Defined in: [packages/graphql-casl/src/accessibleBy.ts:33](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/accessibleBy.ts#L33)

The default filter shape: one subject's CASL conditions, combined with
mongo's boolean operators.

## Type Parameters

### T

`T`

The subject type being filtered.

## Remarks

The leaves are the conditions exactly as written on the rules, so they are
typed against the subject's fields. Only the combining operators are added.
