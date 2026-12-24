# Type Alias: FallbackError

```ts
type FallbackError = 
  | Error
  | string
  | ((original, parent, args, context, info) => Error | Promise<Error>);
```

Defined in: [packages/graphql-casl/src/errorControl.ts:31](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/errorControl.ts#L31)

A replacement error for denials that did not name one: an `Error`, a message, or a mapper.

## Remarks

The mapper receives the original error and the resolver arguments, so the error can vary by field.
