# Type Alias: DenialMode

```ts
type DenialMode = typeof DenialMode[keyof typeof DenialMode];
```

Defined in: [packages/graphql-casl/src/denials.ts:43](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/denials.ts#L43)

What a denied field does — see [ApplyPermissionsOptions.onDeny](../wiki/index.Interface.ApplyPermissionsOptions#ondeny). The
object names each mode, so `onDeny: DenialMode.Filter` reads the same as
`onDeny: 'filter'`.
