# Function: reportDenialsPlugin()

```ts
function reportDenialsPlugin(): ReportDenialsApolloPlugin;
```

Defined in: [packages/graphql-casl/src/apollo.ts:77](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/apollo.ts#L77)

An Apollo Server plugin that reports the denials `onDeny: 'filter'` held for each request.

## Returns

[`ReportDenialsApolloPlugin`](../wiki/apollo.Interface.ReportDenialsApolloPlugin)

The plugin, for Apollo Server's `plugins` array.

## Remarks

It calls [reportDenials](../wiki/index.Function.reportDenials) from `willSendResponse`, formatting the errors as Apollo formats its
own. A request with nothing held is left untouched, whatever the mode. Under incremental delivery the
plugin does not follow the stream, so a denial held for a deferred payload is silently masked.

## Example

```ts
const server = new ApolloServer<Context>({
  schema: applyPermissions<Resolvers>(schema, permissions, { onDeny: 'filter' }),
  plugins: [reportDenialsPlugin()],
});
```
