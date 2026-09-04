# Function: validatePermissions()

```ts
function validatePermissions<TResolvers>(schema, permissions): void;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:860](https://github.com/cubicecho/graphql-casl/blob/efca9980b496e9517fb92bc53971c9eddec2eb5b/packages/graphql-casl/src/applyPermissions.ts#L860)

Checks a [PermissionsMap](../wiki/index.TypeAlias.PermissionsMap) against a schema and throws
[PermissionsError](../wiki/index.Class.PermissionsError) if anything in it is stale — without building any
middleware.

This is the cheap half of [applyPermissions](../wiki/index.Function.applyPermissions). That function validates
*and* wraps a resolver for every guarded field, which is O(fields) and, with a
`fallbackRule` set, means every field in the schema. The wrapping dominates by
orders of magnitude: on a 4,400-type / 35,200-field generated CRUD schema,
`applyPermissions` takes ~1.6s and this takes ~8ms. Validation is the half a
test actually wants.

The check is the same one `applyPermissions` runs, so a map that passes here
passes there.

## Type Parameters

### TResolvers

`TResolvers` = [`AnyResolvers`](../wiki/index.TypeAlias.AnyResolvers)

## Parameters

### schema

`GraphQLSchema`

The schema to check against.

### permissions

[`PermissionsMap`](../wiki/index.TypeAlias.PermissionsMap)\<`NoInfer`\<`TResolvers`\>\>

The map to check.

## Returns

`void`

## Throws

Aggregating *every* problem, not just the first.

## Example

```ts
it('has no stale keys', () => {
  expect(() => validatePermissions(schema, permissions)).not.toThrow();
});
```
