# Interface: AdapterCore\<TFilter\>

Defined in: [packages/graphql-casl/src/conditions.ts:76](https://github.com/cubicecho/graphql-casl/blob/65986115dd8e28ef72fa584513b19f78421884c6/packages/graphql-casl/src/conditions.ts#L76)

The combinators every dialect must supply.

## Extended by

- [`LeafAdapter`](../wiki/index.Interface.LeafAdapter)
- [`SkeletonAdapter`](../wiki/index.Interface.SkeletonAdapter)

## Type Parameters

### TFilter

`TFilter`

## Methods

### and()

```ts
and(filters): TFilter;
```

Defined in: [packages/graphql-casl/src/conditions.ts:78](https://github.com/cubicecho/graphql-casl/blob/65986115dd8e28ef72fa584513b19f78421884c6/packages/graphql-casl/src/conditions.ts#L78)

All of these must hold.

#### Parameters

##### filters

`TFilter`[]

#### Returns

`TFilter`

***

### everything()

```ts
everything(): TFilter;
```

Defined in: [packages/graphql-casl/src/conditions.ts:82](https://github.com/cubicecho/graphql-casl/blob/65986115dd8e28ef72fa584513b19f78421884c6/packages/graphql-casl/src/conditions.ts#L82)

The filter that matches every row — no restriction at all.

#### Returns

`TFilter`

***

### nothing()?

```ts
optional nothing(): TFilter;
```

Defined in: [packages/graphql-casl/src/conditions.ts:87](https://github.com/cubicecho/graphql-casl/blob/65986115dd8e28ef72fa584513b19f78421884c6/packages/graphql-casl/src/conditions.ts#L87)

The filter that matches no row. Optional, and only used by argument
scoping's `onDenyAll: 'nothing'`.

#### Returns

`TFilter`

***

### or()

```ts
or(filters): TFilter;
```

Defined in: [packages/graphql-casl/src/conditions.ts:80](https://github.com/cubicecho/graphql-casl/blob/65986115dd8e28ef72fa584513b19f78421884c6/packages/graphql-casl/src/conditions.ts#L80)

Any of these may hold.

#### Parameters

##### filters

`TFilter`[]

#### Returns

`TFilter`
