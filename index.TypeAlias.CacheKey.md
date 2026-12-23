# Type Alias: CacheKey

```ts
type CacheKey = (parent, args, context, info) => unknown;
```

Defined in: [packages/graphql-casl/src/rules.ts:190](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/rules.ts#L190)

A custom cache key for [rule](../wiki/index.Function.rule)'s `cache` option.

## Parameters

### parent

`unknown`

### args

`unknown`

### context

`any`

### info

`GraphQLResolveInfo`

## Returns

`unknown`

## Remarks

The check is evaluated once per request per distinct key. Primitives compare by value and objects by
identity, and `undefined` skips the cache for that call.

## Example

```ts
const inOrg = rule(
  async (parent: { orgId: string }, _args, ctx) => ctx.orgs.has(parent.orgId),
  { name: 'inOrg', cache: (parent: { orgId: string }) => parent.orgId },
);
```
