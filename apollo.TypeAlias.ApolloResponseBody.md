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

Defined in: [packages/graphql-casl/src/apollo.ts:43](https://github.com/cubicecho/graphql-casl/blob/f6665d8f5e454cede9e8cd297a750f07a6baddd7/packages/graphql-casl/src/apollo.ts#L43)

The response body Apollo Server hands `willSendResponse`: the slice of its
`GraphQLResponseBody` this plugin reads. A `'single'` body is the whole
result; an `'incremental'` one (`@defer` / `@stream`) is a stream of
payloads, which the plugin leaves alone.
