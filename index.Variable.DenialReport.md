# Variable: DenialReport

```ts
const DenialReport: {
  Errors: "errors";
  Extensions: "extensions";
};
```

Defined in: [packages/graphql-casl/src/denials.ts:50](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/denials.ts#L50)

Where a filtered denial is reported — see [ApplyPermissionsOptions.report](../wiki/index.Interface.ApplyPermissionsOptions#report).
The object names each place: `report: DenialReport.Extensions`.

## Type Declaration

### Errors

```ts
readonly Errors: "errors" = 'errors';
```

### Extensions

```ts
readonly Extensions: "extensions" = 'extensions';
```
