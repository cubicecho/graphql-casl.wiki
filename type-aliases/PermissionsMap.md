# Type Alias: PermissionsMap\<TResolvers\>

```ts
type PermissionsMap<TResolvers> = IMiddlewareTypeMap & { [TypeName in keyof TResolvers]?: Rule | { [FieldName in keyof NonNullable<TResolvers[TypeName]>]?: Rule } };
```

Defined in: [rules.ts:67](https://github.com/vantreeseba/graphql-casl/blob/8589d9f7c9abc8e610c9309ad100609e5f694951/src/rules.ts#L67)

The permissions map passed to `graphql-middleware`'s `applyMiddleware`.

Extends `IMiddlewareTypeMap` so it is directly assignable to `applyMiddleware`.
Each type key is optional and maps to either a single [Rule](Rule.md) (applied to
every field of the type) or a per-field map of rules.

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
