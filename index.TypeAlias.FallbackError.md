# Type Alias: FallbackError

```ts
type FallbackError = 
  | Error
  | string
  | ((original, parent, args, context, info) => Error | Promise<Error>);
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:497](https://github.com/cubicecho/graphql-casl/blob/efd55fbff7d7bbfc2f39708c54a4b8b6ff132aa2/packages/graphql-casl/src/applyPermissions.ts#L497)

A replacement error for denials that did not name one: an `Error`, a message,
or a mapper that receives the original error and the resolver arguments.

The mapper is the form that lets a denial become a `GraphQLError` with a code
and extensions, or vary by field.
