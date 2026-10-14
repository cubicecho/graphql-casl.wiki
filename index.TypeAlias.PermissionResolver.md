# Type Alias: PermissionResolver

```ts
type PermissionResolver = (typeName, fieldName) => Rule | undefined;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:290](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/applyPermissions.ts#L290)

Looks up the rule guarding one field, already wrapped with the error-control
and masking options.

## Parameters

### typeName

`string`

### fieldName

`string`

## Returns

[`Rule`](../wiki/index.TypeAlias.Rule) \| `undefined`

## Remarks

Returns `undefined` for a field left unguarded.

This is the whole permission layer minus the binding to `graphql-middleware`
— see [resolvePermissions](../wiki/index.Function.resolvePermissions).
