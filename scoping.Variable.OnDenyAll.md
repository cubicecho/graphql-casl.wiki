# Variable: OnDenyAll

```ts
const OnDenyAll: {
  Deny: "deny";
  Nothing: "nothing";
};
```

Defined in: [packages/graphql-casl/src/scoping.ts:23](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/scoping.ts#L23)

What [scopeArgs](../wiki/scoping.Function.scopeArgs) does when the ability permits no row at all: `OnDenyAll.Nothing` is `'nothing'`.

## Type Declaration

### Deny

```ts
readonly Deny: "deny" = 'deny';
```

### Nothing

```ts
readonly Nothing: "nothing" = 'nothing';
```
