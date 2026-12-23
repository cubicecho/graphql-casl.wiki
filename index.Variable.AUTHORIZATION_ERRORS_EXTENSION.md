# Variable: AUTHORIZATION\_ERRORS\_EXTENSION

```ts
const AUTHORIZATION_ERRORS_EXTENSION: "authorizationErrors" = 'authorizationErrors';
```

Defined in: [packages/graphql-casl/src/denials.ts:36](https://github.com/cubicecho/graphql-casl/blob/04ac36159db98db641cbb4b212c79bf5b809e961/packages/graphql-casl/src/denials.ts#L36)

The response extension [reportDenials](../wiki/index.Function.reportDenials) fills under
`report: 'extensions'` — again Apollo Router's key, holding the same error
objects it would otherwise put in `errors`.
