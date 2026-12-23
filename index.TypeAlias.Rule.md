# Type Alias: Rule

```ts
type Rule = (resolve, parent, args, context, info) => Promise<any>;
```

Defined in: [packages/graphql-casl/src/rules.ts:25](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/rules.ts#L25)

The callable middleware form used in [PermissionsMap](../wiki/index.TypeAlias.PermissionsMap) entries.

## Parameters

### resolve

`ResolveFn`

### parent

`unknown`

### args

`unknown`

### context

`any`

### info

`GraphQLResolveInfo`

## Returns

`Promise`\<`any`\>

## Remarks

A rule receives the wrapped `resolve` plus the standard resolver arguments. It calls `resolve(...)` to
allow the field, or rejects to deny it. An allowed field may hand back a plain value when the resolver is
synchronous, as a GraphQL resolver may.
