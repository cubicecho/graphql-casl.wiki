# Function: resolvePermissions()

```ts
function resolvePermissions<TResolvers>(
   schema, 
   permissions, 
   options?): PermissionResolver;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:875](https://github.com/cubicecho/graphql-casl/blob/7292fe429cf850d0e6b2c279543329971bcc01b5/packages/graphql-casl/src/applyPermissions.ts#L875)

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
