# Function: resolvePermissions()

```ts
function resolvePermissions<TResolvers>(
   schema, 
   permissions, 
   options?): PermissionResolver;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:417](https://github.com/cubicecho/graphql-casl/blob/efd55fbff7d7bbfc2f39708c54a4b8b6ff132aa2/packages/graphql-casl/src/applyPermissions.ts#L417)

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
