# Interface: ReportDenialsApolloPlugin

Defined in: [packages/graphql-casl/src/apollo.ts:51](https://github.com/cubicecho/graphql-casl/blob/65986115dd8e28ef72fa584513b19f78421884c6/packages/graphql-casl/src/apollo.ts#L51)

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

Defined in: [packages/graphql-casl/src/apollo.ts:52](https://github.com/cubicecho/graphql-casl/blob/65986115dd8e28ef72fa584513b19f78421884c6/packages/graphql-casl/src/apollo.ts#L52)

#### Parameters

##### requestContext

###### contextValue

`unknown`

#### Returns

`Promise`\<\{
  `willSendResponse`: `Promise`\<`void`\>;
\}\>
