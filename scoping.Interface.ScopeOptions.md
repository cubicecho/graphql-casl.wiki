# Interface: ScopeOptions\<TFilter\>

Defined in: [packages/graphql-casl/src/scoping.ts:54](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/scoping.ts#L54)

Options for [scopeArgs](../wiki/scoping.Function.scopeArgs).

## Type Parameters

### TFilter

`TFilter`

## Properties

### adapter

```ts
adapter: FilterAdapter<TFilter>;
```

Defined in: [packages/graphql-casl/src/scoping.ts:60](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/scoping.ts#L60)

The dialect to fold the ability's rules into. Must produce whatever the
target argument's input type actually accepts — see the coercion warning in
this module's description.

***

### into?

```ts
optional into?: string;
```

Defined in: [packages/graphql-casl/src/scoping.ts:70](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/scoping.ts#L70)

The argument to inject the filter into.

#### Remarks

Default `'where'`.

`applyPermissions` checks that the field really has an argument by this
name and refuses the map if it does not.

***

### merge?

```ts
optional merge?: (clientFilter, scope) => unknown;
```

Defined in: [packages/graphql-casl/src/scoping.ts:82](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/scoping.ts#L82)

How to combine the caller's own filter with the scope.

#### Parameters

##### clientFilter

`unknown`

##### scope

`TFilter`

#### Returns

`unknown`

#### Remarks

The default is a top-level AND via the adapter —
`adapter.and([clientFilter, scope])`.

Override it only if the dialect needs a different combining shape. Do not
"merge" by spreading keys: a client filter of `{ OR: [...] }` sits beside
the scope's keys rather than under it, and the scope stops applying.

***

### onDenyAll?

```ts
optional onDenyAll?: OnDenyAll;
```

Defined in: [packages/graphql-casl/src/scoping.ts:92](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/scoping.ts#L92)

What to do when the ability permits no row of this subject.

#### Remarks

- `'deny'` (default) — throw `Forbidden`. Honest, and the only safe choice
  for a mutation: a forbidden delete must fail, not silently match nothing.
- `'nothing'` — inject `adapter.nothing()` so the field resolves to an
  empty result. Requires the adapter to supply `nothing`.
