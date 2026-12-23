# Type Alias: PermissionsMap\<TResolvers\>

```ts
type PermissionsMap<TResolvers> = { [TypeName in keyof TResolvers | Wildcard]?: Rule | { [FieldName in (TypeName extends keyof TResolvers ? FieldNamesOf<TResolvers[TypeName]> : AnyFieldName<TResolvers>) | Wildcard]?: Rule } };
```

Defined in: [packages/graphql-casl/src/rules.ts:536](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/rules.ts#L536)

The permissions map applied to a schema via `applyPermissions`: type names, then field names, then
rules.

## Type Parameters

### TResolvers

`TResolvers` = [`AnyResolvers`](../wiki/index.TypeAlias.AnyResolvers)

Your generated `Resolvers` type; without it, [AnyResolvers](../wiki/index.TypeAlias.AnyResolvers).

## Remarks

A type may also map to one rule for all its fields. Exactly one entry guards a field, the most specific.
From highest to lowest, for a `Note` that implements `Node`:

1. `{ Note: { body: rule } }`
2. `{ Node: { body: rule } }`, for a field the interface declares
3. `{ Note: { '*': rule } }` or `{ Note: rule }`
4. `{ Node: { '*': rule } }` or `{ Node: rule }`, and a union's `'*'`
5. `{ '*': { body: rule } }`
6. `{ '*': { '*': rule } }` or `{ '*': rule }`
7. the `fallbackRule` option

## Example

```ts
const permissions: PermissionsMap<Resolvers> = {
  Query: { me: canUser(Actions.read, Subject.User) },
  Mutation: { requestMagicLink: accept, deleteNotes: deny },
  Note: { '*': canUser(Actions.read, Subject.Note), id: accept },
};
```
