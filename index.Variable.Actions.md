# Variable: Actions

```ts
const Actions: {
  create: "create";
  delete: "delete";
  manage: "manage";
  read: "read";
  update: "update";
};
```

Defined in: [packages/graphql-casl/src/ability.ts:21](https://github.com/cubicecho/graphql-casl/blob/65986115dd8e28ef72fa584513b19f78421884c6/packages/graphql-casl/src/ability.ts#L21)

Const object holding every [Action](../wiki/index.TypeAlias.Action) value — use instead of raw strings
in `can`/`cannot` calls and rule definitions to get autocomplete and catch
typos at compile time.

## Type Declaration

### create

```ts
readonly create: "create" = 'create';
```

### delete

```ts
readonly delete: "delete" = 'delete';
```

### manage

```ts
readonly manage: "manage" = 'manage';
```

### read

```ts
readonly read: "read" = 'read';
```

### update

```ts
readonly update: "update" = 'update';
```

## Remarks

The `satisfies` clause validates full coverage: TypeScript errors if `Action`
gains a new value and this object is not updated.
