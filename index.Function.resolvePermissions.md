# Function: resolvePermissions()

```ts
function resolvePermissions<TResolvers>(
   schema, 
   permissions, 
   options?): PermissionResolver;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:417](https://github.com/cubicecho/graphql-casl/blob/212c3f55da85fc84a791eaf163b9bd1de34ff4a0/packages/graphql-casl/src/applyPermissions.ts#L417)

## Type Parameters

### TResolvers

`TResolvers` = [`AnyResolvers`](../wiki/index.TypeAlias.AnyResolvers)

## Parameters

### schema

`GraphQLSchema`

### permissions

[`PermissionsMap`](../wiki/index.TypeAlias.PermissionsMap)\<`NoInfer`\<`TResolvers`\>\>

### options?

[`ApplyPermissionsOptions`](../wiki/index.Interface.ApplyPermissionsOptions)

## Returns

[`PermissionResolver`](../wiki/index.TypeAlias.PermissionResolver)
