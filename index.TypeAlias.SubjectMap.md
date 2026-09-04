# Type Alias: SubjectMap\<TResolvers, TResolversTypes\>

```ts
type SubjectMap<TResolvers, TResolversTypes> = { [K in SubjectName<TResolvers>]: K extends keyof TResolversTypes ? Partial<Awaited<TResolversTypes[K]>> : never };
```

Defined in: [packages/graphql-casl/src/schemaTypes.ts:41](https://github.com/cubicecho/graphql-casl/blob/7292fe429cf850d0e6b2c279543329971bcc01b5/packages/graphql-casl/src/schemaTypes.ts#L41)

Maps each domain name to a `Partial` of its model type via `TResolversTypes`.

`Awaited<>` unwraps `ResolverTypeWrapper<T> = Promise<T> | T`, and `Partial<T>`
lets CASL conditions match any subset of the model's fields.

## Type Parameters

### TResolvers

`TResolvers`

Your generated `Resolvers` type.

### TResolversTypes

`TResolversTypes`

Your generated `ResolversTypes` type.
