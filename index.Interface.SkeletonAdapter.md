# Interface: SkeletonAdapter\<TFilter\>

Defined in: [packages/graphql-casl/src/conditions.ts:99](https://github.com/cubicecho/graphql-casl/blob/f6665d8f5e454cede9e8cd297a750f07a6baddd7/packages/graphql-casl/src/conditions.ts#L99)

A dialect that controls the boolean skeleton and passes conditions through
verbatim.

## Remarks

The leaves are the rule's conditions as written, so a rule using `$in` still
yields `$in` inside a Prisma-shaped tree. Use a [LeafAdapter](../wiki/index.Interface.LeafAdapter) when the
target dialect spells its comparisons differently.

## Extends

- [`AdapterCore`](../wiki/index.Interface.AdapterCore)\<`TFilter`\>

## Type Parameters

### TFilter

`TFilter`

## Properties

### leaf?

```ts
optional leaf?: undefined;
```

Defined in: [packages/graphql-casl/src/conditions.ts:105](https://github.com/cubicecho/graphql-casl/blob/f6665d8f5e454cede9e8cd297a750f07a6baddd7/packages/graphql-casl/src/conditions.ts#L105)

## Methods

### and()

```ts
and(filters): TFilter;
```

Defined in: [packages/graphql-casl/src/conditions.ts:78](https://github.com/cubicecho/graphql-casl/blob/f6665d8f5e454cede9e8cd297a750f07a6baddd7/packages/graphql-casl/src/conditions.ts#L78)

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

Defined in: [packages/graphql-casl/src/conditions.ts:82](https://github.com/cubicecho/graphql-casl/blob/f6665d8f5e454cede9e8cd297a750f07a6baddd7/packages/graphql-casl/src/conditions.ts#L82)

The filter that matches every row — no restriction at all.

#### Returns

`TFilter`

#### Inherited from

[`AdapterCore`](../wiki/index.Interface.AdapterCore).[`everything`](../wiki/index.Interface.AdapterCore#everything)

***

### nothing()?

```ts
optional nothing(): TFilter;
```

Defined in: [packages/graphql-casl/src/conditions.ts:87](https://github.com/cubicecho/graphql-casl/blob/f6665d8f5e454cede9e8cd297a750f07a6baddd7/packages/graphql-casl/src/conditions.ts#L87)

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

Defined in: [packages/graphql-casl/src/conditions.ts:80](https://github.com/cubicecho/graphql-casl/blob/f6665d8f5e454cede9e8cd297a750f07a6baddd7/packages/graphql-casl/src/conditions.ts#L80)

Any of these may hold.

#### Parameters

##### filters

`TFilter`[]

#### Returns

`TFilter`

#### Inherited from

[`AdapterCore`](../wiki/index.Interface.AdapterCore).[`or`](../wiki/index.Interface.AdapterCore#or)

***

### rule()

```ts
rule(conditions, inverted): TFilter;
```

Defined in: [packages/graphql-casl/src/conditions.ts:104](https://github.com/cubicecho/graphql-casl/blob/f6665d8f5e454cede9e8cd297a750f07a6baddd7/packages/graphql-casl/src/conditions.ts#L104)

One rule's conditions as a filter. An `inverted` rule (`cannot`) must come
back **negated** — it is a restriction, not a permission.

#### Parameters

##### conditions

`object`

##### inverted

`boolean`

#### Returns

`TFilter`
