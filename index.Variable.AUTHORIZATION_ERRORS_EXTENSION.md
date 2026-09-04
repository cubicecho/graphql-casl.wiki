# Variable: AUTHORIZATION\_ERRORS\_EXTENSION

```ts
const AUTHORIZATION_ERRORS_EXTENSION: "authorizationErrors" = 'authorizationErrors';
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:323](https://github.com/cubicecho/graphql-casl/blob/e3183f787462e8b331fd86d208bc57e6309c9e48/packages/graphql-casl/src/applyPermissions.ts#L323)

The response extension [reportDenials](../wiki/index.Function.reportDenials) fills under
`report: 'extensions'` — again Apollo Router's key, holding the same error
objects it would otherwise put in `errors`.
