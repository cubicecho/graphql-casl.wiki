# Type Alias: ParentOf\<TResolverField\>

```ts
type ParentOf<TResolverField> = TResolverField extends (parent, ...rest) => unknown ? TParent : unknown;
```

Defined in: [packages/graphql-casl/src/schemaTypes.ts:57](https://github.com/cubicecho/graphql-casl/blob/f70ceaeee4aa6dc031316504888e797fba8bb2fc/packages/graphql-casl/src/schemaTypes.ts#L57)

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
