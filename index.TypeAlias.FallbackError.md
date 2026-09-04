# Type Alias: FallbackError

```ts
type FallbackError = 
  | Error
  | string
  | ((original, parent, args, context, info) => Error | Promise<Error>);
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:862](https://github.com/cubicecho/graphql-casl/blob/e3183f787462e8b331fd86d208bc57e6309c9e48/packages/graphql-casl/src/applyPermissions.ts#L862)

A replacement error for denials that did not name one: an `Error`, a message,
or a mapper that receives the original error and the resolver arguments.

The mapper is the form that lets a denial become a `GraphQLError` with a code
and extensions, or vary by field.
