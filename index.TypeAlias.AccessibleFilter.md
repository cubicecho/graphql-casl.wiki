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

Defined in: [packages/graphql-casl/src/accessibleBy.ts:23](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/accessibleBy.ts#L23)

The default filter shape: one subject's CASL conditions, combined with mongo's boolean operators.

## Type Parameters

### T

`T`

The subject type being filtered.

## Remarks

The leaves are the conditions as written on the rules, so they are typed against the subject's fields.
