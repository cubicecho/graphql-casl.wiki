# Type Alias: FallbackError

```ts
type FallbackError = 
  | Error
  | string
  | ((original, parent, args, context, info) => Error | Promise<Error>);
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:1034](https://github.com/cubicecho/graphql-casl/blob/ed82a9046fc4ac9d5742d2e46083d2efdcb3c35f/packages/graphql-casl/src/applyPermissions.ts#L1034)

A replacement error for denials that did not name one: an `Error`, a message,
or a mapper that receives the original error and the resolver arguments.

The mapper is the form that lets a denial become a `GraphQLError` with a code
and extensions, or vary by field.
