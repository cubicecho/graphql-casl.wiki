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

Defined in: [ability.ts:19](https://github.com/vantreeseba/graphql-casl/blob/ad3092198c1a38d0afdeda0658a49f92579fa812/src/ability.ts#L19)

Const object holding every [Action](../wiki/TypeAlias.Action) value — use instead of raw strings
in `can`/`cannot` calls and rule definitions to get autocomplete and catch
typos at compile time.

The `satisfies` clause validates full coverage: TypeScript errors if `Action`
gains a new value and this object is not updated.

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
