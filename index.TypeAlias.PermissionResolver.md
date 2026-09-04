# Type Alias: PermissionResolver

```ts
type PermissionResolver = (typeName, fieldName) => Rule | undefined;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:642](https://github.com/cubicecho/graphql-casl/blob/e3183f787462e8b331fd86d208bc57e6309c9e48/packages/graphql-casl/src/applyPermissions.ts#L642)

Looks up the rule guarding one field, already wrapped with the error-control
and masking options. Returns `undefined` for a field left unguarded.

This is the whole permission layer minus the binding to `graphql-middleware`
— see [resolvePermissions](../wiki/index.Function.resolvePermissions).

## Parameters

### typeName

`string`

### fieldName

`string`

## Returns

[`Rule`](../wiki/index.TypeAlias.Rule) \| `undefined`
