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

Defined in: [packages/graphql-casl/src/apollo.ts:35](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/apollo.ts#L35)

The slice of Apollo Server's `GraphQLResponseBody` this plugin reads.

## Remarks

A `'single'` body is the whole result. An `'incremental'` one (`@defer`, `@stream`) is a stream of
payloads, which the plugin leaves alone.
