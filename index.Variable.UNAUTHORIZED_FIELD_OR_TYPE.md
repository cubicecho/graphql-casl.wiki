# Variable: UNAUTHORIZED\_FIELD\_OR\_TYPE

```ts
const UNAUTHORIZED_FIELD_OR_TYPE: "UNAUTHORIZED_FIELD_OR_TYPE" = 'UNAUTHORIZED_FIELD_OR_TYPE';
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:479](https://github.com/cubicecho/graphql-casl/blob/efca9980b496e9517fb92bc53971c9eddec2eb5b/packages/graphql-casl/src/applyPermissions.ts#L479)

The `extensions.code` a denial carries under `onDeny: 'filter'`.

It is Apollo Router's code for a field its authorization directives removed
from a query, so clients and tooling that already handle the router's partial
responses handle these without learning a second vocabulary.
