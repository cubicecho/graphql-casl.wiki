# Variable: UNAUTHORIZED\_FIELD\_OR\_TYPE

```ts
const UNAUTHORIZED_FIELD_OR_TYPE: "UNAUTHORIZED_FIELD_OR_TYPE" = 'UNAUTHORIZED_FIELD_OR_TYPE';
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:316](https://github.com/cubicecho/graphql-casl/blob/de41722187f9305f10bc7dd79c22f0365a379ad0/packages/graphql-casl/src/applyPermissions.ts#L316)

The `extensions.code` a denial carries under `onDeny: 'filter'`.

It is Apollo Router's code for a field its authorization directives removed
from a query, so clients and tooling that already handle the router's partial
responses handle these without learning a second vocabulary.
