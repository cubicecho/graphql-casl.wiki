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

Defined in: [packages/graphql-casl/src/apollo.ts:43](https://github.com/cubicecho/graphql-casl/blob/65986115dd8e28ef72fa584513b19f78421884c6/packages/graphql-casl/src/apollo.ts#L43)

The response body Apollo Server hands `willSendResponse`: the slice of its
`GraphQLResponseBody` this plugin reads. A `'single'` body is the whole
result; an `'incremental'` one (`@defer` / `@stream`) is a stream of
payloads, which the plugin leaves alone.
