# Type Alias: SubjectName\<TResolvers\>

```ts
type SubjectName<TResolvers> = string & keyof { [K in keyof TResolvers as K extends string ? K extends RootOperations ? never : NonNullable<TResolvers[K]> extends GraphQLScalarType ? never : K : never]: unknown };
```

Defined in: [packages/graphql-casl/src/schemaTypes.ts:16](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/schemaTypes.ts#L16)

Derives the domain type names from any generated `Resolvers` type.

## Type Parameters

### TResolvers

`TResolvers`

Your generated `Resolvers` type.

## Remarks

It leaves out the root operation types and custom scalars, whose value in `Resolvers` is a
`GraphQLScalarType`. The key remapping makes it a concrete string union.
