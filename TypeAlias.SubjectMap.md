# Type Alias: SubjectMap\<TResolvers, TResolversTypes\>

```ts
type SubjectMap<TResolvers, TResolversTypes> = { [K in SubjectName<TResolvers>]: K extends keyof TResolversTypes ? Partial<Awaited<TResolversTypes[K]>> : never };
```

Defined in: [schemaTypes.ts:41](https://github.com/vantreeseba/graphql-casl/blob/732e4f05ffe619f23dbd31418bb136547fac4a8b/packages/graphql-casl/src/schemaTypes.ts#L41)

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
