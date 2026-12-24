# Function: resolvePermissions()

```ts
function resolvePermissions<TResolvers>(
   schema, 
   permissions, 
   options?): PermissionResolver;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:202](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/applyPermissions.ts#L202)

Resolves a [PermissionsMap](../wiki/index.TypeAlias.PermissionsMap) against a schema into a per-field lookup, without applying it to
anything.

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

The [ApplyPermissionsOptions](../wiki/index.Interface.ApplyPermissionsOptions).

## Returns

[`PermissionResolver`](../wiki/index.TypeAlias.PermissionResolver)

A lookup from type and field name to the rule guarding that field.

## Throws

[PermissionsError](../wiki/index.Class.PermissionsError) If the map does not line up with the schema, or the options contradict each other.

## Remarks

Use it to enforce the map through another integration, with the same precedence, `fallbackRule`
coverage and error control as [applyPermissions](../wiki/index.Function.applyPermissions). Lookups are memoized, so calling it per
resolver call is cheap.

## Example

```ts
const permissionFor = resolvePermissions<Resolvers>(schema, permissions);
const rule = permissionFor(info.parentType.name, info.fieldName);
return rule ? rule(resolver, root, args, context, info) : resolver(root, args, context, info);
```
