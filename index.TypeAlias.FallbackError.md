# Type Alias: FallbackError

```ts
type FallbackError = 
  | Error
  | string
  | ((original, parent, args, context, info) => Error | Promise<Error>);
```

Defined in: [packages/graphql-casl/src/errorControl.ts:31](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/errorControl.ts#L31)

A replacement error for denials that did not name one: an `Error`, a message, or a mapper.

## Remarks

The mapper receives the original error and the resolver arguments, so the error can vary by field.
