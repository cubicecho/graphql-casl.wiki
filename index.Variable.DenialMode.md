# Variable: DenialMode

```ts
const DenialMode: {
  Filter: "filter";
  Mask: "mask";
  Reject: "reject";
};
```

Defined in: [packages/graphql-casl/src/denials.ts:43](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/denials.ts#L43)

What a denied field does — see [ApplyPermissionsOptions.onDeny](../wiki/index.Interface.ApplyPermissionsOptions#ondeny). The
object names each mode, so `onDeny: DenialMode.Filter` reads the same as
`onDeny: 'filter'`.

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
