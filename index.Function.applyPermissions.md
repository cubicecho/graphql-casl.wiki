# Function: applyPermissions()

```ts
function applyPermissions<TResolvers>(
   schema, 
   permissions, 
   options?): GraphQLSchema;
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:388](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/applyPermissions.ts#L388)

Applies a [PermissionsMap](../wiki/index.TypeAlias.PermissionsMap) to an executable schema via `graphql-middleware`.

## Type Parameters

### TResolvers

`TResolvers` = [`AnyResolvers`](../wiki/index.TypeAlias.AnyResolvers)

Your generated `Resolvers` type.

## Parameters

### schema

`GraphQLSchema`

The executable schema to guard.

### permissions

[`PermissionsMap`](../wiki/index.TypeAlias.PermissionsMap)\<`NoInfer`\<`TResolvers`\>\>

The permissions map to enforce.

### options?

[`ApplyPermissionsOptions`](../wiki/index.Interface.ApplyPermissionsOptions)

The [ApplyPermissionsOptions](../wiki/index.Interface.ApplyPermissionsOptions).

## Returns

`GraphQLSchema`

A guarded copy of the schema, or the same schema with `inPlace` or `disabled`.

## Throws

[PermissionsError](../wiki/index.Class.PermissionsError) If the map does not line up with the schema, or the options contradict each other.

## Remarks

The map is validated against the schema first, and every problem is listed in one error. Types and
fields it does not name are left unguarded unless [ApplyPermissionsOptions.fallbackRule](../wiki/index.Interface.ApplyPermissionsOptions#fallbackrule) is set.
See [PermissionsMap](../wiki/index.TypeAlias.PermissionsMap) for which entry guards a field when several match.

## Example

```ts
const schema = applyPermissions<Resolvers>(makeExecutableSchema({ typeDefs, resolvers }), permissions);
```
