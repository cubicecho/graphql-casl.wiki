# Type Alias: ArgsOf\<TResolverField\>

```ts
type ArgsOf<TResolverField> = TResolverField extends (parent, args, ...rest) => unknown ? TArgs : Record<string, unknown>;
```

Defined in: [schemaTypes.ts:75](https://github.com/vantreeseba/graphql-casl/blob/7d92ab7c83fb0ebd1f22b7beec537d11865944d6/src/schemaTypes.ts#L75)

Extracts the args type from a generated resolver field. Falls back to
`Record<string, unknown>` for fields that take no args.

## Type Parameters

### TResolverField

`TResolverField`

A field of a generated `*Resolvers` type.

## Example

```ts
type M = MutationResolvers['updateUsers'];
type A = ArgsOf<M>; // MutationUpdateUsersArgs
```
