# Interface: LeafAdapter\<TFilter\>

Defined in: [packages/graphql-casl/src/conditions.ts:117](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/conditions.ts#L117)

A dialect that controls the leaves as well as the skeleton.

## Remarks

Each comparison in a rule's conditions is delivered as one
[LeafCondition](../wiki/index.Interface.LeafCondition); the walker handles dotted paths, multi-operator
objects, and the `$and`/`$or`/`$nor` groups that rehydrated database rules
can contain.

## Extends

- [`AdapterCore`](../wiki/index.Interface.AdapterCore)\<`TFilter`\>

## Type Parameters

### TFilter

`TFilter`

## Properties

### rule?

```ts
optional rule?: undefined;
```

Defined in: [packages/graphql-casl/src/conditions.ts:122](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/conditions.ts#L122)

## Methods

### and()

```ts
and(filters): TFilter;
```

Defined in: [packages/graphql-casl/src/conditions.ts:78](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/conditions.ts#L78)

All of these must hold.

#### Parameters

##### filters

`TFilter`[]

#### Returns

`TFilter`

#### Inherited from

[`AdapterCore`](../wiki/index.Interface.AdapterCore).[`and`](../wiki/index.Interface.AdapterCore#and)

***

### everything()

```ts
everything(): TFilter;
```

Defined in: [packages/graphql-casl/src/conditions.ts:82](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/conditions.ts#L82)

The filter that matches every row — no restriction at all.

#### Returns

`TFilter`

#### Inherited from

[`AdapterCore`](../wiki/index.Interface.AdapterCore).[`everything`](../wiki/index.Interface.AdapterCore#everything)

***

### leaf()

```ts
leaf(condition): TFilter;
```

Defined in: [packages/graphql-casl/src/conditions.ts:119](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/conditions.ts#L119)

One comparison as a filter.

#### Parameters

##### condition

[`LeafCondition`](../wiki/index.Interface.LeafCondition)

#### Returns

`TFilter`

***

### not()

```ts
not(filter): TFilter;
```

Defined in: [packages/graphql-casl/src/conditions.ts:121](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/conditions.ts#L121)

Negation — used for `cannot` rules and for `$nor`.

#### Parameters

##### filter

`TFilter`

#### Returns

`TFilter`

***

### nothing()?

```ts
optional nothing(): TFilter;
```

Defined in: [packages/graphql-casl/src/conditions.ts:87](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/conditions.ts#L87)

The filter that matches no row. Optional, and only used by argument
scoping's `onDenyAll: 'nothing'`.

#### Returns

`TFilter`

#### Inherited from

[`AdapterCore`](../wiki/index.Interface.AdapterCore).[`nothing`](../wiki/index.Interface.AdapterCore#nothing)

***

### or()

```ts
or(filters): TFilter;
```

Defined in: [packages/graphql-casl/src/conditions.ts:80](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/conditions.ts#L80)

Any of these may hold.

#### Parameters

##### filters

`TFilter`[]

#### Returns

`TFilter`

#### Inherited from

[`AdapterCore`](../wiki/index.Interface.AdapterCore).[`or`](../wiki/index.Interface.AdapterCore#or)
