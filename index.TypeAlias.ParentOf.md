# Type Alias: ParentOf\<TResolverField\>

```ts
type ParentOf<TResolverField> = TResolverField extends (parent, ...rest) => unknown ? TParent : unknown;
```

Defined in: [packages/graphql-casl/src/schemaTypes.ts:52](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/schemaTypes.ts#L52)

Extracts the parent (the object being resolved) from a generated resolver field.

## Type Parameters

### TResolverField

`TResolverField`

A field of a generated `*Resolvers` type.

## Example

```ts
type F = NoteResolvers['id'];
type P = ParentOf<F>; // Note
```
