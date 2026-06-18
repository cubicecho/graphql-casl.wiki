# Type Alias: Rule

```ts
type Rule = (resolve, parent, args, context, info) => Promise<any>;
```

Defined in: [rules.ts:26](https://github.com/vantreeseba/graphql-casl/blob/260d2dd6fa3985c005c9e399a2a25f3998dd8f83/src/rules.ts#L26)

The callable middleware form used in [PermissionsMap](../wiki/TypeAlias.PermissionsMap) entries.

A rule receives the wrapped `resolve` function plus the standard resolver
arguments. It either calls `resolve(...)` to allow the field, or throws to
deny it. `createCan` produces rules that enforce CASL abilities;
[accept](../wiki/Variable.accept) and [deny](../wiki/Variable.deny) are the always-pass / always-fail primitives.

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
