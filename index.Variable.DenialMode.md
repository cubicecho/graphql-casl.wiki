# Variable: DenialMode

```ts
const DenialMode: {
  Filter: "filter";
  Mask: "mask";
  Reject: "reject";
};
```

Defined in: [packages/graphql-casl/src/denials.ts:30](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/denials.ts#L30)

What a denied field does: `DenialMode.Filter` is `'filter'`. See [ApplyPermissionsOptions.onDeny](../wiki/index.Interface.ApplyPermissionsOptions#ondeny).

## Type Declaration

### Filter

```ts
readonly Filter: "filter" = 'filter';
```

### Mask

```ts
readonly Mask: "mask" = 'mask';
```

### Reject

```ts
readonly Reject: "reject" = 'reject';
```
