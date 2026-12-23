# Variable: DenialMode

```ts
const DenialMode: {
  Filter: "filter";
  Mask: "mask";
  Reject: "reject";
};
```

Defined in: [packages/graphql-casl/src/denials.ts:43](https://github.com/cubicecho/graphql-casl/blob/04ac36159db98db641cbb4b212c79bf5b809e961/packages/graphql-casl/src/denials.ts#L43)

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
