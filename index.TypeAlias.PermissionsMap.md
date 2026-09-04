# Type Alias: PermissionsMap\<TResolvers\>

```ts
type PermissionsMap<TResolvers> = { [TypeName in keyof TResolvers | Wildcard]?: Rule | { [FieldName in (TypeName extends keyof TResolvers ? FieldNamesOf<TResolvers[TypeName]> : AnyFieldName<TResolvers>) | Wildcard]?: Rule } };
```

Defined in: [packages/graphql-casl/src/rules.ts:511](https://github.com/cubicecho/graphql-casl/blob/e3183f787462e8b331fd86d208bc57e6309c9e48/packages/graphql-casl/src/rules.ts#L511)

The permissions map applied to a schema via `applyPermissions`.

Every key is validated against your generated `Resolvers`: type names come
from `keyof TResolvers` and field names from each type's resolver keys, so a
mistyped or unknown type/field is a compile error. Each type key is optional
and maps to either a single [Rule](../wiki/index.TypeAlias.Rule) (applied to every field of the type)
or a per-field map of rules.

The abstract-type discriminators `__isTypeOf` and `__resolveType` are excluded
from the field keys — `graphql-middleware` never wraps them, so a rule attached
to one would never run.

[Wildcard](../wiki/index.TypeAlias.Wildcard) (`'*'`) is accepted in either position. Wildcards never
compose: exactly one rule guards a field, and the most specific entry wins.
From highest precedence to lowest:

1. `{ Note: { body: rule } }` — a named field of a named type
2. `{ Note: { '*': rule } }` (or `{ Note: rule }`) — any field of a named type
3. `{ '*': { body: rule } }` — a named field of any type
4. `{ '*': { '*': rule } }` (or `{ '*': rule }`) — any field of any type

Below all of those sits `applyPermissions`'s `fallbackRule` option, and below
that, no guard at all.

## Type Parameters

### TResolvers

`TResolvers` = [`AnyResolvers`](../wiki/index.TypeAlias.AnyResolvers)

Your generated `Resolvers` type. Defaults to
[AnyResolvers](../wiki/index.TypeAlias.AnyResolvers), which accepts any type and field name and leaves the
checking to `applyPermissions`'s runtime schema walk.

## Example

```ts
const permissions: PermissionsMap<Resolvers> = {
  Query: { me: canUser(Actions.read, Subject.User) },
  Mutation: { requestMagicLink: accept, deleteNotes: deny },
  Note: { '*': canUser(Actions.read, Subject.Note), id: accept },
};
```
