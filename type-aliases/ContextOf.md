# Type Alias: ContextOf\<TResolverField\>

```ts
type ContextOf<TResolverField> = TResolverField extends (parent, args, context, ...rest) => unknown ? TContext : unknown;
```

Defined in: [schemaTypes.ts:93](https://github.com/vantreeseba/graphql-casl/blob/8589d9f7c9abc8e610c9309ad100609e5f694951/src/schemaTypes.ts#L93)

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
