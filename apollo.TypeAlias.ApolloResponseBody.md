# Type Alias: ApolloResponseBody

```ts
type ApolloResponseBody = 
  | {
  kind: "single";
  singleResult: FormattedExecutionResult;
}
  | {
  kind: "incremental";
};
```

Defined in: [packages/graphql-casl/src/apollo.ts:47](https://github.com/cubicecho/graphql-casl/blob/7292fe429cf850d0e6b2c279543329971bcc01b5/packages/graphql-casl/src/apollo.ts#L47)

The response body Apollo Server hands `willSendResponse`: the slice of its
`GraphQLResponseBody` this plugin reads. A `'single'` body is the whole
result; an `'incremental'` one (`@defer` / `@stream`) is a stream of
payloads, which the plugin leaves alone.
