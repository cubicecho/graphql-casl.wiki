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

Defined in: [packages/graphql-casl/src/accessibleBy.ts:33](https://github.com/cubicecho/graphql-casl/blob/f6665d8f5e454cede9e8cd297a750f07a6baddd7/packages/graphql-casl/src/accessibleBy.ts#L33)

The default filter shape: one subject's CASL conditions, combined with
mongo's boolean operators.

## Type Parameters

### T

`T`

The subject type being filtered.

## Remarks

The leaves are the conditions exactly as written on the rules, so they are
typed against the subject's fields. Only the combining operators are added.
