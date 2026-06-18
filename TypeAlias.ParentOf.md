# Type Alias: ParentOf\<TResolverField\>

```ts
type ParentOf<TResolverField> = TResolverField extends (parent, ...rest) => unknown ? TParent : unknown;
```

Defined in: [schemaTypes.ts:57](https://github.com/vantreeseba/graphql-casl/blob/34c51b09f63beada4ec6c0e55a42a64b5a330830/src/schemaTypes.ts#L57)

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
