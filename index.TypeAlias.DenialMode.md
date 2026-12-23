# Type Alias: DenialMode

```ts
type DenialMode = typeof DenialMode[keyof typeof DenialMode];
```

Defined in: [packages/graphql-casl/src/denials.ts:43](https://github.com/cubicecho/graphql-casl/blob/f6665d8f5e454cede9e8cd297a750f07a6baddd7/packages/graphql-casl/src/denials.ts#L43)

What a denied field does — see [ApplyPermissionsOptions.onDeny](../wiki/index.Interface.ApplyPermissionsOptions#ondeny). The
object names each mode, so `onDeny: DenialMode.Filter` reads the same as
`onDeny: 'filter'`.
