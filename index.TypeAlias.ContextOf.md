# Type Alias: ContextOf\<TResolverField\>

```ts
type ContextOf<TResolverField> = TResolverField extends (parent, args, context, ...rest) => unknown ? TContext : unknown;
```

Defined in: [packages/graphql-casl/src/schemaTypes.ts:93](https://github.com/cubicecho/graphql-casl/blob/3d20ddc89b2beef35d047a183813e20ddff73580/packages/graphql-casl/src/schemaTypes.ts#L93)

Extracts the context type from a generated resolver field.

## Type Parameters

### TResolverField

`TResolverField`

A field of a generated `*Resolvers` type.

## Example

```ts
type M = MutationResolvers['updateUsers'];
type C = ContextOf<M>; // Context
```
