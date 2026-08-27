# Type Alias: ArgsOf\<TResolverField\>

```ts
type ArgsOf<TResolverField> = TResolverField extends (parent, args, ...rest) => unknown ? TArgs : Record<string, unknown>;
```

Defined in: [packages/graphql-casl/src/schemaTypes.ts:75](https://github.com/cubicecho/graphql-casl/blob/27e2d9187e122d9b1b9349051c45e89f3650b994/packages/graphql-casl/src/schemaTypes.ts#L75)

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
