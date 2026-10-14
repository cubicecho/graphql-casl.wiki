# Type Alias: SubjectMap\<TResolvers, TResolversTypes\>

```ts
type SubjectMap<TResolvers, TResolversTypes> = { [K in SubjectName<TResolvers>]: K extends keyof TResolversTypes ? Partial<Awaited<TResolversTypes[K]>> : never };
```

Defined in: [packages/graphql-casl/src/schemaTypes.ts:43](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/schemaTypes.ts#L43)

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
