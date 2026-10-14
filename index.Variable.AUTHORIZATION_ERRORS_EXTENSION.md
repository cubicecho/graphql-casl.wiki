# Variable: AUTHORIZATION\_ERRORS\_EXTENSION

```ts
const AUTHORIZATION_ERRORS_EXTENSION: "authorizationErrors" = 'authorizationErrors';
```

Defined in: [packages/graphql-casl/src/denials.ts:36](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/denials.ts#L36)

The response extension [reportDenials](../wiki/index.Function.reportDenials) fills under
`report: 'extensions'` — again Apollo Router's key, holding the same error
objects it would otherwise put in `errors`.
