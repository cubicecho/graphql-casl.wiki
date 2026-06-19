# Function: applyPermissions()

```ts
function applyPermissions<TResolvers>(schema, permissions): GraphQLSchema;
```

Defined in: [rules.ts:98](https://github.com/vantreeseba/graphql-casl/blob/732e4f05ffe619f23dbd31418bb136547fac4a8b/packages/graphql-casl/src/rules.ts#L98)

Applies a [PermissionsMap](../wiki/TypeAlias.PermissionsMap) to an executable schema via `graphql-middleware`.

Prefer this over calling `applyMiddleware` directly: `PermissionsMap` is
intentionally narrower than `IMiddlewareTypeMap` so it can validate type and
field names, and this helper performs the single widening cast at the boundary
so consumers never have to.

## Type Parameters

### TResolvers

`TResolvers`

Your generated `Resolvers` type.

## Parameters

### schema

`GraphQLSchema`

The executable schema to guard.

### permissions

[`PermissionsMap`](../wiki/TypeAlias.PermissionsMap)\<`TResolvers`\>

The permissions map to enforce.

## Returns

`GraphQLSchema`

The schema wrapped with the permission middleware.

## Example

```ts
const schema = applyPermissions<Resolvers>(makeExecutableSchema({ typeDefs, resolvers }), permissions);
```
