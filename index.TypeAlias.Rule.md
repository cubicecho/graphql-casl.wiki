# Type Alias: Rule

```ts
type Rule = (resolve, parent, args, context, info) => Promise<any>;
```

Defined in: [packages/graphql-casl/src/rules.ts:30](https://github.com/cubicecho/graphql-casl/blob/62fcb3236f2b2f0821ba46839b9eb29f75694021/packages/graphql-casl/src/rules.ts#L30)

The callable middleware form used in [PermissionsMap](../wiki/index.TypeAlias.PermissionsMap) entries.

A rule receives the wrapped `resolve` function plus the standard resolver
arguments. It either calls `resolve(...)` to allow the field, or throws to
deny it. `createCan` produces rules that enforce CASL abilities;
[accept](../wiki/index.Variable.accept) and [deny](../wiki/index.Variable.deny) are the always-pass / always-fail primitives.

The declared return type is a promise, and a denial is always delivered as a
rejection. An *allowed* field, though, may hand back whatever `resolve`
returned — a plain value when the resolver is synchronous — exactly as a
GraphQL resolver may. Callers `await` the result, which handles both.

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
