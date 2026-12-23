# Variable: DenialMode

```ts
const DenialMode: {
  Filter: "filter";
  Mask: "mask";
  Reject: "reject";
};
```

Defined in: [packages/graphql-casl/src/denials.ts:30](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/denials.ts#L30)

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
