# Variable: UNAUTHORIZED\_FIELD\_OR\_TYPE

```ts
const UNAUTHORIZED_FIELD_OR_TYPE: "UNAUTHORIZED_FIELD_OR_TYPE" = 'UNAUTHORIZED_FIELD_OR_TYPE';
```

Defined in: [packages/graphql-casl/src/denials.ts:29](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/denials.ts#L29)

The `extensions.code` a denial carries under `onDeny: 'filter'`.

## Remarks

It is Apollo Router's code for a field its authorization directives removed
from a query, so clients and tooling that already handle the router's partial
responses handle these without learning a second vocabulary.
