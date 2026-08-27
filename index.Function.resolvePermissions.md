# Function: resolvePermissions()

```ts
function resolvePermissions<TResolvers>(
   schema, 
   permissions, 
   options?): PermissionResolver;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:383](https://github.com/cubicecho/graphql-casl/blob/71d46b3bf6df6700a13fdf2cbef296b182c73e6a/packages/graphql-casl/src/applyPermissions.ts#L383)

Resolves a [PermissionsMap](../wiki/index.TypeAlias.PermissionsMap) against a schema into a per-field lookup,
without applying it to anything.

[applyPermissions](../wiki/index.Function.applyPermissions) is this plus `graphql-middleware`. Use this directly to
enforce the same map through another integration — an envelop plugin, an
Apollo plugin, hand-wrapped resolvers — and get identical wildcard precedence,
`fallbackRule` coverage, error control and masking, rather than a second
implementation that drifts.

The map is validated up front, exactly as `applyPermissions` validates it, so
a mismatched map fails at wiring time rather than mid-query. Lookups are
memoized, so calling this per resolver call is cheap.

## Type Parameters

### TResolvers

`TResolvers`

Your generated `Resolvers` type.

## Parameters

### schema

`GraphQLSchema`

The schema the map is checked against.

### permissions

[`PermissionsMap`](../wiki/index.TypeAlias.PermissionsMap)\<`TResolvers`\>

The permissions map to resolve.

### options?

[`ApplyPermissionsOptions`](../wiki/index.Interface.ApplyPermissionsOptions)

Optional [ApplyPermissionsOptions](../wiki/index.Interface.ApplyPermissionsOptions).

## Returns

[`PermissionResolver`](../wiki/index.TypeAlias.PermissionResolver)

A lookup from type and field name to the rule guarding that field.

## Throws

[PermissionsError](../wiki/index.Class.PermissionsError) if the map does not line up with the schema.

## Example

```ts
const permissionFor = resolvePermissions<Resolvers>(schema, permissions);
const rule = permissionFor(info.parentType.name, info.fieldName);
return rule ? rule(resolver, root, args, context, info) : resolver(root, args, context, info);
```
