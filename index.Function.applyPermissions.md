# Function: applyPermissions()

```ts
function applyPermissions<TResolvers>(
   schema, 
   permissions, 
   options?): GraphQLSchema;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:1101](https://github.com/cubicecho/graphql-casl/blob/62fcb3236f2b2f0821ba46839b9eb29f75694021/packages/graphql-casl/src/applyPermissions.ts#L1101)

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
[ApplyPermissionsOptions.fallbackRule](../wiki/index.Interface.ApplyPermissionsOptions#fallbackrule) to invert that.

This is also where the error-control options apply, since they have to wrap
every guarded field: [ApplyPermissionsOptions.fallbackError](../wiki/index.Interface.ApplyPermissionsOptions#fallbackerror) replaces the
generic denial error, [ApplyPermissionsOptions.allowExternalErrors](../wiki/index.Interface.ApplyPermissionsOptions#allowexternalerrors)
governs whether resolver errors reach the client, and
[ApplyPermissionsOptions.debug](../wiki/index.Interface.ApplyPermissionsOptions#debug) surfaces a rule's own failures instead of
reporting them as denials, and [ApplyPermissionsOptions.onDeny](../wiki/index.Interface.ApplyPermissionsOptions#ondeny) filters
or masks a denied field rather than raising an error.

The returned schema is a guarded *copy* built by `graphql-middleware`. That
rebuild is where all the time goes on a big schema;
[ApplyPermissionsOptions.inPlace](../wiki/index.Interface.ApplyPermissionsOptions#inplace) guards the schema you passed instead
and skips it.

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

The schema wrapped with the permission middleware — or, with
`inPlace`, the same schema, now guarded.

## Throws

[PermissionsError](../wiki/index.Class.PermissionsError) if the map does not line up with the schema.

## Example

```ts
const schema = applyPermissions<Resolvers>(makeExecutableSchema({ typeDefs, resolvers }), permissions);
```
