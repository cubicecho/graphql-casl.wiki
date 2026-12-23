# Function: validatePermissions()

```ts
function validatePermissions<TResolvers>(schema, permissions): void;
```

Defined in: [packages/graphql-casl/src/mapValidation.ts:440](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/mapValidation.ts#L440)

Checks a [PermissionsMap](../wiki/index.TypeAlias.PermissionsMap) against a schema without building any middleware.

## Type Parameters

### TResolvers

`TResolvers` = [`AnyResolvers`](../wiki/index.TypeAlias.AnyResolvers)

Your generated `Resolvers` type.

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

[PermissionsError](../wiki/index.Class.PermissionsError) If anything in the map is stale; it lists *every* problem.

## Remarks

It runs the check [applyPermissions](../wiki/index.Function.applyPermissions) runs, so a map that passes here passes there. It wraps no
resolver, which makes it much cheaper on a big schema.

## Example

```ts
it('has no stale keys', () => {
  expect(() => validatePermissions(schema, permissions)).not.toThrow();
});
```
