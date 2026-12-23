# Function: applyPermissions()

```ts
function applyPermissions<TResolvers>(
   schema, 
   permissions, 
   options?): GraphQLSchema;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:540](https://github.com/cubicecho/graphql-casl/blob/04ac36159db98db641cbb4b212c79bf5b809e961/packages/graphql-casl/src/applyPermissions.ts#L540)

Applies a [PermissionsMap](../wiki/index.TypeAlias.PermissionsMap) to an executable schema via `graphql-middleware`.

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

## Remarks

The map is validated against the schema first: unknown types and fields,
non-function rules, and entries that would be silently inert (introspection
types, a named field on a union) all raise a [PermissionsError](../wiki/index.Class.PermissionsError) listing
every problem at once. This catches what `PermissionsMap`'s compile-time keys
cannot — rules loaded from a database, built in plain JavaScript, or written
against a schema that has since drifted.

An entry keyed on an interface guards that field on every type implementing
it, and a `'*'` entry on a union guards every field of every member; an
implementor's own entry overrides either. Two interfaces that both cover a
field of one implementor are ambiguous and rejected until the implementor
chooses — see [PermissionsMap](../wiki/index.TypeAlias.PermissionsMap) for the precedence table.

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

## Example

```ts
const schema = applyPermissions<Resolvers>(makeExecutableSchema({ typeDefs, resolvers }), permissions);
```
