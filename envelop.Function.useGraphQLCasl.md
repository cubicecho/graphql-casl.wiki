# Function: useGraphQLCasl()

```ts
function useGraphQLCasl<TResolvers, TContext>(options): Plugin<TContext>;
```

Defined in: [packages/graphql-casl/src/envelop.ts:76](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/envelop.ts#L76)

An envelop plugin that enforces a [PermissionsMap](../wiki/index.TypeAlias.PermissionsMap).

## Type Parameters

### TResolvers

`TResolvers`

Your generated `Resolvers` type.

### TContext

`TContext` *extends* `Record`\<`string`, `any`\> = `Record`\<`string`, `any`\>

The plugin's context type.

## Parameters

### options

[`GraphQLCaslPluginOptions`](../wiki/envelop.Interface.GraphQLCaslPluginOptions)\<`TResolvers`\>

The map and the [ApplyPermissionsOptions](../wiki/index.Interface.ApplyPermissionsOptions).

## Returns

`Plugin`\<`TContext`\>

The envelop plugin.

## Throws

`PermissionsError` If the options contradict each other.

## Remarks

The map is validated when envelop provides a schema, and again when one is swapped in; a stale map
throws a `PermissionsError` there. A field with no resolver of its own is guarded too. Filtered denials
are merged into the result, so there is no [reportDenials](../wiki/index.Function.reportDenials) call to add.

## Example

```ts
const getEnveloped = envelop({
  plugins: [useSchema(schema), useGraphQLCasl<Resolvers>({ permissions })],
});
```
