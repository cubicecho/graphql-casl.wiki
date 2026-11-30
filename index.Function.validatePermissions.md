# Function: validatePermissions()

```ts
function validatePermissions<TResolvers>(schema, permissions): void;
```

Defined in: [packages/graphql-casl/src/mapValidation.ts:462](https://github.com/cubicecho/graphql-casl/blob/65986115dd8e28ef72fa584513b19f78421884c6/packages/graphql-casl/src/mapValidation.ts#L462)

Checks a [PermissionsMap](../wiki/index.TypeAlias.PermissionsMap) against a schema and throws
[PermissionsError](../wiki/index.Class.PermissionsError) if anything in it is stale — without building any
middleware.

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

[PermissionsError](../wiki/index.Class.PermissionsError) Aggregating *every* problem, not just the first.

## Remarks

This is the cheap half of [applyPermissions](../wiki/index.Function.applyPermissions). That function validates
*and* wraps a resolver for every guarded field, which is O(fields) and, with a
`fallbackRule` set, means every field in the schema. The wrapping dominates by
orders of magnitude: on a 4,400-type / 35,200-field generated CRUD schema,
`applyPermissions` takes ~1.6s and this takes ~8ms. Validation is the half a
test actually wants.

The check is the same one `applyPermissions` runs, so a map that passes here
passes there.

## Example

```ts
it('has no stale keys', () => {
  expect(() => validatePermissions(schema, permissions)).not.toThrow();
});
```
