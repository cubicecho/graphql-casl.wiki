# Interface: ReportDenialsApolloPlugin

Defined in: [packages/graphql-casl/src/apollo.ts:43](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/apollo.ts#L43)

The slice of Apollo Server's `ApolloServerPlugin` that [reportDenialsPlugin](../wiki/apollo.Function.reportDenialsPlugin) implements.

## Remarks

Every hook Apollo defines is optional, so the object goes into `plugins` as it is.

## Methods

### requestDidStart()

```ts
requestDidStart(requestContext): Promise<{
  willSendResponse: Promise<void>;
}>;
```

Defined in: [packages/graphql-casl/src/apollo.ts:44](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/apollo.ts#L44)

#### Parameters

##### requestContext

###### contextValue

`unknown`

#### Returns

`Promise`\<\{
  `willSendResponse`: `Promise`\<`void`\>;
\}\>
