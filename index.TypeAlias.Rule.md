# Type Alias: Rule

```ts
type Rule = (resolve, parent, args, context, info) => Promise<any>;
```

Defined in: [packages/graphql-casl/src/rules.ts:25](https://github.com/cubicecho/graphql-casl/blob/eae739a1e708528fea7126208cd89f272d7d417d/packages/graphql-casl/src/rules.ts#L25)

The callable middleware form used in [PermissionsMap](../wiki/index.TypeAlias.PermissionsMap) entries.

A rule receives the wrapped `resolve` function plus the standard resolver
arguments. It either calls `resolve(...)` to allow the field, or throws to
deny it. `createCan` produces rules that enforce CASL abilities;
[accept](../wiki/index.Variable.accept) and [deny](../wiki/index.Variable.deny) are the always-pass / always-fail primitives.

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
