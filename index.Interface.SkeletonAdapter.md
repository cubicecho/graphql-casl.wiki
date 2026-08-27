# Interface: SkeletonAdapter\<TFilter\>

Defined in: [packages/graphql-casl/src/conditions.ts:95](https://github.com/cubicecho/graphql-casl/blob/eb06d54bb68d8b04075dbba546da61d364b28b48/packages/graphql-casl/src/conditions.ts#L95)

A dialect that controls the boolean skeleton and passes conditions through
verbatim.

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

Defined in: [packages/graphql-casl/src/conditions.ts:101](https://github.com/cubicecho/graphql-casl/blob/eb06d54bb68d8b04075dbba546da61d364b28b48/packages/graphql-casl/src/conditions.ts#L101)

## Methods

### and()

```ts
and(filters): TFilter;
```

Defined in: [packages/graphql-casl/src/conditions.ts:75](https://github.com/cubicecho/graphql-casl/blob/eb06d54bb68d8b04075dbba546da61d364b28b48/packages/graphql-casl/src/conditions.ts#L75)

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

Defined in: [packages/graphql-casl/src/conditions.ts:79](https://github.com/cubicecho/graphql-casl/blob/eb06d54bb68d8b04075dbba546da61d364b28b48/packages/graphql-casl/src/conditions.ts#L79)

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

Defined in: [packages/graphql-casl/src/conditions.ts:84](https://github.com/cubicecho/graphql-casl/blob/eb06d54bb68d8b04075dbba546da61d364b28b48/packages/graphql-casl/src/conditions.ts#L84)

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

Defined in: [packages/graphql-casl/src/conditions.ts:77](https://github.com/cubicecho/graphql-casl/blob/eb06d54bb68d8b04075dbba546da61d364b28b48/packages/graphql-casl/src/conditions.ts#L77)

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

Defined in: [packages/graphql-casl/src/conditions.ts:100](https://github.com/cubicecho/graphql-casl/blob/eb06d54bb68d8b04075dbba546da61d364b28b48/packages/graphql-casl/src/conditions.ts#L100)

One rule's conditions as a filter. An `inverted` rule (`cannot`) must come
back **negated** — it is a restriction, not a permission.

#### Parameters

##### conditions

`object`

##### inverted

`boolean`

#### Returns

`TFilter`
