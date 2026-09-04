# Type Alias: SubjectName\<TResolvers\>

```ts
type SubjectName<TResolvers> = string & keyof { [K in keyof TResolvers as K extends string ? K extends RootOperations ? never : NonNullable<TResolvers[K]> extends GraphQLScalarType ? never : K : never]: unknown };
```

Defined in: [packages/graphql-casl/src/schemaTypes.ts:21](https://github.com/cubicecho/graphql-casl/blob/7292fe429cf850d0e6b2c279543329971bcc01b5/packages/graphql-casl/src/schemaTypes.ts#L21)

Derives the domain type names from any generated `Resolvers` type by excluding:

- Root operation types (`Query`, `Mutation`, `Subscription`)
- Custom scalar types (whose value is a `GraphQLScalarType` in `Resolvers`)

The key remapping evaluates eagerly so consumers receive a concrete string
union, and `string &` ensures only string literal keys are retained.

## Type Parameters

### TResolvers

`TResolvers`

Your generated `Resolvers` type.
