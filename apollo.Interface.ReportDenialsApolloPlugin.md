# Interface: ReportDenialsApolloPlugin

Defined in: [packages/graphql-casl/src/apollo.ts:57](https://github.com/cubicecho/graphql-casl/blob/efca9980b496e9517fb92bc53971c9eddec2eb5b/packages/graphql-casl/src/apollo.ts#L57)

The slice of Apollo Server's `ApolloServerPlugin` that
[reportDenialsPlugin](../wiki/apollo.Function.reportDenialsPlugin) implements. Structurally compatible with the real
interface — every hook Apollo defines is optional — so the returned object
goes straight into `plugins` without a type from `@apollo/server`.

## Methods

### requestDidStart()

```ts
requestDidStart(requestContext): Promise<{
  willSendResponse: Promise<void>;
}>;
```

Defined in: [packages/graphql-casl/src/apollo.ts:58](https://github.com/cubicecho/graphql-casl/blob/efca9980b496e9517fb92bc53971c9eddec2eb5b/packages/graphql-casl/src/apollo.ts#L58)

#### Parameters

##### requestContext

###### contextValue

`unknown`

#### Returns

`Promise`\<\{
  `willSendResponse`: `Promise`\<`void`\>;
\}\>
