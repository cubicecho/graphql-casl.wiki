# Function: resolvePermissions()

```ts
function resolvePermissions<TResolvers>(
   schema, 
   permissions, 
   options?): PermissionResolver;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:322](https://github.com/cubicecho/graphql-casl/blob/04ac36159db98db641cbb4b212c79bf5b809e961/packages/graphql-casl/src/applyPermissions.ts#L322)

Resolves a [PermissionsMap](../wiki/index.TypeAlias.PermissionsMap) against a schema into a per-field lookup,
without applying it to anything.

## Type Parameters

### TResolvers

`TResolvers` = [`AnyResolvers`](../wiki/index.TypeAlias.AnyResolvers)

Your generated `Resolvers` type.

## Parameters

### schema

`GraphQLSchema`

The schema the map is checked against.

### permissions

[`PermissionsMap`](../wiki/index.TypeAlias.PermissionsMap)\<`NoInfer`\<`TResolvers`\>\>

The permissions map to resolve.

### options?

[`ApplyPermissionsOptions`](../wiki/index.Interface.ApplyPermissionsOptions)

Optional [ApplyPermissionsOptions](../wiki/index.Interface.ApplyPermissionsOptions).

## Returns

[`PermissionResolver`](../wiki/index.TypeAlias.PermissionResolver)

A lookup from type and field name to the rule guarding that field.

## Throws

[PermissionsError](../wiki/index.Class.PermissionsError) if the map does not line up with the schema.

## Remarks

[applyPermissions](../wiki/index.Function.applyPermissions) is this plus `graphql-middleware`. Use this directly to
enforce the same map through another integration — an Apollo plugin,
hand-wrapped resolvers — and get identical wildcard precedence,
`fallbackRule` coverage, error control and masking, rather than a second
implementation that drifts. The `@vantreeseba/graphql-casl/envelop` entry
point is exactly that, already written.

The map is validated up front, exactly as `applyPermissions` validates it, so
a mismatched map fails at wiring time rather than mid-query. Lookups are
memoized, so calling this per resolver call is cheap.

## Example

```ts
const permissionFor = resolvePermissions<Resolvers>(schema, permissions);
const rule = permissionFor(info.parentType.name, info.fieldName);
return rule ? rule(resolver, root, args, context, info) : resolver(root, args, context, info);
```
