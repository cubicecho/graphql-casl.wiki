# Interface: AdapterCore\<TFilter\>

Defined in: [packages/graphql-casl/src/conditions.ts:73](https://github.com/cubicecho/graphql-casl/blob/efc87ca7b1604b6a6bec65adaf1c86b41095fdd8/packages/graphql-casl/src/conditions.ts#L73)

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

Defined in: [packages/graphql-casl/src/conditions.ts:75](https://github.com/cubicecho/graphql-casl/blob/efc87ca7b1604b6a6bec65adaf1c86b41095fdd8/packages/graphql-casl/src/conditions.ts#L75)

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

Defined in: [packages/graphql-casl/src/conditions.ts:79](https://github.com/cubicecho/graphql-casl/blob/efc87ca7b1604b6a6bec65adaf1c86b41095fdd8/packages/graphql-casl/src/conditions.ts#L79)

The filter that matches every row — no restriction at all.

#### Returns

`TFilter`

***

### nothing()?

```ts
optional nothing(): TFilter;
```

Defined in: [packages/graphql-casl/src/conditions.ts:84](https://github.com/cubicecho/graphql-casl/blob/efc87ca7b1604b6a6bec65adaf1c86b41095fdd8/packages/graphql-casl/src/conditions.ts#L84)

The filter that matches no row. Optional, and only used by argument
scoping's `onDenyAll: 'nothing'`.

#### Returns

`TFilter`

***

### or()

```ts
or(filters): TFilter;
```

Defined in: [packages/graphql-casl/src/conditions.ts:77](https://github.com/cubicecho/graphql-casl/blob/efc87ca7b1604b6a6bec65adaf1c86b41095fdd8/packages/graphql-casl/src/conditions.ts#L77)

Any of these may hold.

#### Parameters

##### filters

`TFilter`[]

#### Returns

`TFilter`
