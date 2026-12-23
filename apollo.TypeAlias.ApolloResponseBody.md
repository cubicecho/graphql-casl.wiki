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

Defined in: [packages/graphql-casl/src/apollo.ts:35](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/apollo.ts#L35)

The slice of Apollo Server's `GraphQLResponseBody` this plugin reads.

## Remarks

A `'single'` body is the whole result. An `'incremental'` one (`@defer`, `@stream`) is a stream of
payloads, which the plugin leaves alone.
