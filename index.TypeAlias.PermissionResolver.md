# Type Alias: PermissionResolver

```ts
type PermissionResolver = (typeName, fieldName) => Rule | undefined;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:354](https://github.com/cubicecho/graphql-casl/blob/a639fbc584d7feba900c9a13aad41f287985b5b6/packages/graphql-casl/src/applyPermissions.ts#L354)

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
