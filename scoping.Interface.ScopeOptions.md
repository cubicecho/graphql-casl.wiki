# Interface: ScopeOptions\<TFilter\>

Defined in: [packages/graphql-casl/src/scoping.ts:27](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/scoping.ts#L27)

Options for [scopeArgs](../wiki/scoping.Function.scopeArgs).

## Type Parameters

### TFilter

`TFilter`

## Properties

### adapter

```ts
adapter: FilterAdapter<TFilter>;
```

Defined in: [packages/graphql-casl/src/scoping.ts:32](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/scoping.ts#L32)

The dialect to fold the ability's rules into. It must produce what the target argument's input type
accepts.

***

### into?

```ts
optional into?: string;
```

Defined in: [packages/graphql-casl/src/scoping.ts:41](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/scoping.ts#L41)

The argument to inject the filter into.

#### Default Value

`'where'`

#### Remarks

`applyPermissions` rejects the map if the field has no argument by this name.

***

### merge?

```ts
optional merge?: (clientFilter, scope) => unknown;
```

Defined in: [packages/graphql-casl/src/scoping.ts:51](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/scoping.ts#L51)

How to combine the caller's own filter with the scope.

#### Parameters

##### clientFilter

`unknown`

##### scope

`TFilter`

#### Returns

`unknown`

#### Default Value

`adapter.and([clientFilter, scope])`

#### Remarks

Never merge by spreading keys: a client filter of `{ OR: [...] }` would sit beside the scope, and the
scope would stop applying.

***

### onDenyAll?

```ts
optional onDenyAll?: OnDenyAll;
```

Defined in: [packages/graphql-casl/src/scoping.ts:61](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/scoping.ts#L61)

What to do when the ability permits no row of this subject.

#### Default Value

`'deny'`

#### Remarks

`'deny'` throws `Forbidden`, and is the only safe choice for a mutation. `'nothing'` injects
`adapter.nothing()`, which the adapter must supply, so the field resolves to an empty result.
