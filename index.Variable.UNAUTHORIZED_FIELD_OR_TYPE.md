# Variable: UNAUTHORIZED\_FIELD\_OR\_TYPE

```ts
const UNAUTHORIZED_FIELD_OR_TYPE: "UNAUTHORIZED_FIELD_OR_TYPE" = 'UNAUTHORIZED_FIELD_OR_TYPE';
```

Defined in: [packages/graphql-casl/src/denials.ts:29](https://github.com/cubicecho/graphql-casl/blob/f6665d8f5e454cede9e8cd297a750f07a6baddd7/packages/graphql-casl/src/denials.ts#L29)

The `extensions.code` a denial carries under `onDeny: 'filter'`.

## Remarks

It is Apollo Router's code for a field its authorization directives removed
from a query, so clients and tooling that already handle the router's partial
responses handle these without learning a second vocabulary.
