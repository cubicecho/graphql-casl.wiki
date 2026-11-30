# Type Alias: SubjectMap\<TResolvers, TResolversTypes\>

```ts
type SubjectMap<TResolvers, TResolversTypes> = { [K in SubjectName<TResolvers>]: K extends keyof TResolversTypes ? Partial<Awaited<TResolversTypes[K]>> : never };
```

Defined in: [packages/graphql-casl/src/schemaTypes.ts:45](https://github.com/cubicecho/graphql-casl/blob/65986115dd8e28ef72fa584513b19f78421884c6/packages/graphql-casl/src/schemaTypes.ts#L45)

Maps each domain name to a `Partial` of its model type via `TResolversTypes`.

## Type Parameters

### TResolvers

`TResolvers`

Your generated `Resolvers` type.

### TResolversTypes

`TResolversTypes`

Your generated `ResolversTypes` type.

## Remarks

`Awaited<>` unwraps `ResolverTypeWrapper<T> = Promise<T> | T`, and `Partial<T>`
lets CASL conditions match any subset of the model's fields.
