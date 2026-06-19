# Type Alias: PermissionsMap\<TResolvers\>

```ts
type PermissionsMap<TResolvers> = { [TypeName in keyof TResolvers]?: Rule | { [FieldName in keyof NonNullable<TResolvers[TypeName]>]?: Rule } };
```

Defined in: [rules.ts:73](https://github.com/vantreeseba/graphql-casl/blob/732e4f05ffe619f23dbd31418bb136547fac4a8b/packages/graphql-casl/src/rules.ts#L73)

The permissions map applied to a schema via [applyPermissions](../wiki/Function.applyPermissions).

Every key is validated against your generated `Resolvers`: type names come
from `keyof TResolvers` and field names from each type's resolver keys, so a
mistyped or unknown type/field is a compile error. Each type key is optional
and maps to either a single [Rule](../wiki/TypeAlias.Rule) (applied to every field of the type)
or a per-field map of rules.

Because the keys are validated this is structurally narrower than
`graphql-middleware`'s `IMiddlewareTypeMap`; pass it through
[applyPermissions](../wiki/Function.applyPermissions) rather than `applyMiddleware` directly.

## Type Parameters

### TResolvers

`TResolvers`

Your generated `Resolvers` type.

## Example

```ts
const permissions: PermissionsMap<Resolvers> = {
  Query: { me: canUser(Actions.read, Subject.User) },
  Mutation: { requestMagicLink: accept, deleteNotes: deny },
};
```
