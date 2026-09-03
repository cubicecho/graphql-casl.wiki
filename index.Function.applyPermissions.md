# Function: applyPermissions()

```ts
function applyPermissions<TResolvers>(
   schema, 
   permissions, 
   options?): GraphQLSchema;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:645](https://github.com/cubicecho/graphql-casl/blob/3d20ddc89b2beef35d047a183813e20ddff73580/packages/graphql-casl/src/applyPermissions.ts#L645)

Applies a [PermissionsMap](../wiki/index.TypeAlias.PermissionsMap) to an executable schema via `graphql-middleware`.

The map is validated against the schema first: unknown types and fields,
non-function rules, and entries that would be silently inert (introspection
types, and interfaces/unions, whose fields are resolved against the concrete
object type) all raise a [PermissionsError](../wiki/index.Class.PermissionsError) listing every problem at once.
This catches what `PermissionsMap`'s compile-time keys cannot — rules loaded
from a database, built in plain JavaScript, or written against a schema that has
since drifted.

Types not named in the map are left unguarded — the map is a whitelist of what
to guard, not a schema-coverage guarantee. Pass
[ApplyPermissionsOptions.fallbackRule](../wiki/envelop.Interface.GraphQLCaslPluginOptions#fallbackrule) to invert that.

This is also where the error-control options apply, since they have to wrap
every guarded field: [ApplyPermissionsOptions.fallbackError](../wiki/envelop.Interface.GraphQLCaslPluginOptions#fallbackerror) replaces the
generic denial error, [ApplyPermissionsOptions.allowExternalErrors](../wiki/envelop.Interface.GraphQLCaslPluginOptions#allowexternalerrors)
governs whether resolver errors reach the client, and
[ApplyPermissionsOptions.debug](../wiki/envelop.Interface.GraphQLCaslPluginOptions#debug) surfaces a rule's own failures instead of
reporting them as denials, and [ApplyPermissionsOptions.maskDenials](../wiki/envelop.Interface.GraphQLCaslPluginOptions#maskdenials)
resolves a denied field to `null`/`[]` rather than raising an error.

## Type Parameters

### TResolvers

`TResolvers` = [`AnyResolvers`](../wiki/index.TypeAlias.AnyResolvers)

Your generated `Resolvers` type.

## Parameters

### schema

`GraphQLSchema`

The executable schema to guard.

### permissions

[`PermissionsMap`](../wiki/index.TypeAlias.PermissionsMap)\<`NoInfer`\<`TResolvers`\>\>

The permissions map to enforce.

### options?

[`ApplyPermissionsOptions`](../wiki/index.Interface.ApplyPermissionsOptions)

Optional [ApplyPermissionsOptions](../wiki/index.Interface.ApplyPermissionsOptions).

## Returns

`GraphQLSchema`

The schema wrapped with the permission middleware.

## Throws

[PermissionsError](../wiki/index.Class.PermissionsError) if the map does not line up with the schema.

## Example

```ts
const schema = applyPermissions<Resolvers>(makeExecutableSchema({ typeDefs, resolvers }), permissions);
```
