# Variable: UNAUTHORIZED\_FIELD\_OR\_TYPE

```ts
const UNAUTHORIZED_FIELD_OR_TYPE: "UNAUTHORIZED_FIELD_OR_TYPE" = 'UNAUTHORIZED_FIELD_OR_TYPE';
```

Defined in: [packages/graphql-casl/src/applyPermissions.ts:479](https://github.com/cubicecho/graphql-casl/blob/7292fe429cf850d0e6b2c279543329971bcc01b5/packages/graphql-casl/src/applyPermissions.ts#L479)

The `extensions.code` a denial carries under `onDeny: 'filter'`.

It is Apollo Router's code for a field its authorization directives removed
from a query, so clients and tooling that already handle the router's partial
responses handle these without learning a second vocabulary.
