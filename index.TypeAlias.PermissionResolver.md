# Type Alias: PermissionResolver

```ts
type PermissionResolver = (typeName, fieldName) => Rule | undefined;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:355](https://github.com/cubicecho/graphql-casl/blob/3d20ddc89b2beef35d047a183813e20ddff73580/packages/graphql-casl/src/applyPermissions.ts#L355)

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
