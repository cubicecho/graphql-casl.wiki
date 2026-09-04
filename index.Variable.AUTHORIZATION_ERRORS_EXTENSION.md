# Variable: AUTHORIZATION\_ERRORS\_EXTENSION

```ts
const AUTHORIZATION_ERRORS_EXTENSION: "authorizationErrors" = 'authorizationErrors';
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:486](https://github.com/cubicecho/graphql-casl/blob/d005822ac764564437f453e4fffa5375d40a30f6/packages/graphql-casl/src/applyPermissions.ts#L486)

The response extension [reportDenials](../wiki/index.Function.reportDenials) fills under
`report: 'extensions'` — again Apollo Router's key, holding the same error
objects it would otherwise put in `errors`.
