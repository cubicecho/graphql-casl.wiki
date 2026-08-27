# Interface: ScopeOptions\<TFilter\>

Defined in: [packages/graphql-casl/src/scoping.ts:41](https://github.com/cubicecho/graphql-casl/blob/eb06d54bb68d8b04075dbba546da61d364b28b48/packages/graphql-casl/src/scoping.ts#L41)

Options for [scopeArgs](../wiki/scoping.Function.scopeArgs).

## Type Parameters

### TFilter

`TFilter`

## Properties

### adapter

```ts
adapter: FilterAdapter<TFilter>;
```

Defined in: [packages/graphql-casl/src/scoping.ts:47](https://github.com/cubicecho/graphql-casl/blob/eb06d54bb68d8b04075dbba546da61d364b28b48/packages/graphql-casl/src/scoping.ts#L47)

The dialect to fold the ability's rules into. Must produce whatever the
target argument's input type actually accepts — see the coercion warning in
this module's description.

***

### into?

```ts
optional into?: string;
```

Defined in: [packages/graphql-casl/src/scoping.ts:54](https://github.com/cubicecho/graphql-casl/blob/eb06d54bb68d8b04075dbba546da61d364b28b48/packages/graphql-casl/src/scoping.ts#L54)

The argument to inject the filter into. Default `'where'`.

`applyPermissions` checks that the field really has an argument by this
name and refuses the map if it does not.

***

### merge?

```ts
optional merge?: (clientFilter, scope) => unknown;
```

Defined in: [packages/graphql-casl/src/scoping.ts:63](https://github.com/cubicecho/graphql-casl/blob/eb06d54bb68d8b04075dbba546da61d364b28b48/packages/graphql-casl/src/scoping.ts#L63)

How to combine the caller's own filter with the scope. The default is a
top-level AND via the adapter — `adapter.and([clientFilter, scope])`.

Override it only if the dialect needs a different combining shape. Do not
"merge" by spreading keys: a client filter of `{ OR: [...] }` sits beside
the scope's keys rather than under it, and the scope stops applying.

#### Parameters

##### clientFilter

`unknown`

##### scope

`TFilter`

#### Returns

`unknown`

***

### onDenyAll?

```ts
optional onDenyAll?: OnDenyAll;
```

Defined in: [packages/graphql-casl/src/scoping.ts:72](https://github.com/cubicecho/graphql-casl/blob/eb06d54bb68d8b04075dbba546da61d364b28b48/packages/graphql-casl/src/scoping.ts#L72)

What to do when the ability permits no row of this subject.

- `'deny'` (default) — throw `Forbidden`. Honest, and the only safe choice
  for a mutation: a forbidden delete must fail, not silently match nothing.
- `'nothing'` — inject `adapter.nothing()` so the field resolves to an
  empty result. Requires the adapter to supply `nothing`.
