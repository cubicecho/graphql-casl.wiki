# Type Alias: SubjectName\<TResolvers\>

```ts
type SubjectName<TResolvers> = string & keyof { [K in keyof TResolvers as K extends string ? K extends RootOperations ? never : NonNullable<TResolvers[K]> extends GraphQLScalarType ? never : K : never]: unknown };
```

Defined in: [packages/graphql-casl/src/schemaTypes.ts:22](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/schemaTypes.ts#L22)

Derives the domain type names from any generated `Resolvers` type by excluding:

## Type Parameters

### TResolvers

`TResolvers`

Your generated `Resolvers` type.

## Remarks

- Root operation types (`Query`, `Mutation`, `Subscription`)
- Custom scalar types (whose value is a `GraphQLScalarType` in `Resolvers`)

The key remapping evaluates eagerly so consumers receive a concrete string
union, and `string &` ensures only string literal keys are retained.
