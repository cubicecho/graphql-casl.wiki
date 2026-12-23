# Type Alias: PermissionResolver

```ts
type PermissionResolver = (typeName, fieldName) => Rule | undefined;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:290](https://github.com/cubicecho/graphql-casl/blob/04ac36159db98db641cbb4b212c79bf5b809e961/packages/graphql-casl/src/applyPermissions.ts#L290)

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
