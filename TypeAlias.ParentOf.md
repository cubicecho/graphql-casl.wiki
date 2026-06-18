# Type Alias: ParentOf\<TResolverField\>

```ts
type ParentOf<TResolverField> = TResolverField extends (parent, ...rest) => unknown ? TParent : unknown;
```

Defined in: [schemaTypes.ts:57](https://github.com/vantreeseba/graphql-casl/blob/6e1b7458c6d6224f3c2fd32bf203d5688e5e0f5a/src/schemaTypes.ts#L57)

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
