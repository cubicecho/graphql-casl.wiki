# Variable: DenialReport

```ts
const DenialReport: {
  Errors: "errors";
  Extensions: "extensions";
};
```

Defined in: [packages/graphql-casl/src/denials.ts:50](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/denials.ts#L50)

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
