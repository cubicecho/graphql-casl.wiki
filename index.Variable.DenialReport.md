# Variable: DenialReport

```ts
const DenialReport: {
  Errors: "errors";
  Extensions: "extensions";
};
```

Defined in: [packages/graphql-casl/src/denials.ts:50](https://github.com/cubicecho/graphql-casl/blob/65986115dd8e28ef72fa584513b19f78421884c6/packages/graphql-casl/src/denials.ts#L50)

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
