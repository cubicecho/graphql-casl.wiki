# Interface: AdapterCore\<TFilter\>

Defined in: [packages/graphql-casl/src/conditions.ts:63](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/conditions.ts#L63)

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

Defined in: [packages/graphql-casl/src/conditions.ts:65](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/conditions.ts#L65)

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

Defined in: [packages/graphql-casl/src/conditions.ts:69](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/conditions.ts#L69)

The filter that matches every row.

#### Returns

`TFilter`

***

### nothing()?

```ts
optional nothing(): TFilter;
```

Defined in: [packages/graphql-casl/src/conditions.ts:71](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/conditions.ts#L71)

The filter that matches no row. Only argument scoping's `onDenyAll: 'nothing'` needs it.

#### Returns

`TFilter`

***

### or()

```ts
or(filters): TFilter;
```

Defined in: [packages/graphql-casl/src/conditions.ts:67](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/conditions.ts#L67)

Any of these may hold.

#### Parameters

##### filters

`TFilter`[]

#### Returns

`TFilter`
