# Interface: ReportDenialsApolloPlugin

Defined in: [packages/graphql-casl/src/apollo.ts:57](https://github.com/cubicecho/graphql-casl/blob/7292fe429cf850d0e6b2c279543329971bcc01b5/packages/graphql-casl/src/apollo.ts#L57)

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

Defined in: [packages/graphql-casl/src/apollo.ts:58](https://github.com/cubicecho/graphql-casl/blob/7292fe429cf850d0e6b2c279543329971bcc01b5/packages/graphql-casl/src/apollo.ts#L58)

#### Parameters

##### requestContext

###### contextValue

`unknown`

#### Returns

`Promise`\<\{
  `willSendResponse`: `Promise`\<`void`\>;
\}\>
