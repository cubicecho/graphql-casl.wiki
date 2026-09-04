# Type Alias: FallbackError

```ts
type FallbackError = 
  | Error
  | string
  | ((original, parent, args, context, info) => Error | Promise<Error>);
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:862](https://github.com/cubicecho/graphql-casl/blob/e519d3b47f5e488543d34fbf7b89daf35414fe80/packages/graphql-casl/src/applyPermissions.ts#L862)

A replacement error for denials that did not name one: an `Error`, a message,
or a mapper that receives the original error and the resolver arguments.

The mapper is the form that lets a denial become a `GraphQLError` with a code
and extensions, or vary by field.
