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

Defined in: [packages/graphql-casl/src/accessibleBy.ts:31](https://github.com/cubicecho/graphql-casl/blob/62fcb3236f2b2f0821ba46839b9eb29f75694021/packages/graphql-casl/src/accessibleBy.ts#L31)

The default filter shape: one subject's CASL conditions, combined with
mongo's boolean operators.

The leaves are the conditions exactly as written on the rules, so they are
typed against the subject's fields. Only the combining operators are added.

## Type Parameters

### T

`T`

The subject type being filtered.
