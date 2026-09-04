# Type Alias: ArgsOf\<TResolverField\>

```ts
type ArgsOf<TResolverField> = TResolverField extends (parent, args, ...rest) => unknown ? TArgs : Record<string, unknown>;
```

Defined in: [packages/graphql-casl/src/schemaTypes.ts:75](https://github.com/cubicecho/graphql-casl/blob/e519d3b47f5e488543d34fbf7b89daf35414fe80/packages/graphql-casl/src/schemaTypes.ts#L75)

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
