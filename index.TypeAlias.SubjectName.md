# Type Alias: SubjectName\<TResolvers\>

```ts
type SubjectName<TResolvers> = string & keyof { [K in keyof TResolvers as K extends string ? K extends RootOperations ? never : NonNullable<TResolvers[K]> extends GraphQLScalarType ? never : K : never]: unknown };
```

Defined in: [packages/graphql-casl/src/schemaTypes.ts:24](https://github.com/cubicecho/graphql-casl/blob/04ac36159db98db641cbb4b212c79bf5b809e961/packages/graphql-casl/src/schemaTypes.ts#L24)

Derives the domain type names from any generated `Resolvers` type.

## Type Parameters

### TResolvers

`TResolvers`

Your generated `Resolvers` type.

## Remarks

Excludes:

- Root operation types (`Query`, `Mutation`, `Subscription`)
- Custom scalar types (whose value is a `GraphQLScalarType` in `Resolvers`)

The key remapping evaluates eagerly so consumers receive a concrete string
union, and `string &` ensures only string literal keys are retained.
