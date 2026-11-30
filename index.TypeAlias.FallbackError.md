# Type Alias: FallbackError

```ts
type FallbackError = 
  | Error
  | string
  | ((original, parent, args, context, info) => Error | Promise<Error>);
```

Defined in: [packages/graphql-casl/src/errorControl.ts:34](https://github.com/cubicecho/graphql-casl/blob/65986115dd8e28ef72fa584513b19f78421884c6/packages/graphql-casl/src/errorControl.ts#L34)

A replacement error for denials that did not name one: an `Error`, a message,
or a mapper that receives the original error and the resolver arguments.

## Remarks

The mapper is the form that lets a denial become a `GraphQLError` with a code
and extensions, or vary by field.
