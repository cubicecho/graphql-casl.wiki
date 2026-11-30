# Variable: OnDenyAll

```ts
const OnDenyAll: {
  Deny: "deny";
  Nothing: "nothing";
};
```

Defined in: [packages/graphql-casl/src/scoping.ts:50](https://github.com/cubicecho/graphql-casl/blob/65986115dd8e28ef72fa584513b19f78421884c6/packages/graphql-casl/src/scoping.ts#L50)

What [scopeArgs](../wiki/scoping.Function.scopeArgs) does when the ability permits no row at all. The
object names each choice: `onDenyAll: OnDenyAll.Nothing`.

## Type Declaration

### Deny

```ts
readonly Deny: "deny" = 'deny';
```

### Nothing

```ts
readonly Nothing: "nothing" = 'nothing';
```
