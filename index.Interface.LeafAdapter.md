# Interface: LeafAdapter\<TFilter\>

Defined in: [packages/graphql-casl/src/conditions.ts:98](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/conditions.ts#L98)

A dialect that controls the comparisons as well as the boolean operators.

## Remarks

Each comparison arrives as one [LeafCondition](../wiki/index.Interface.LeafCondition). The walker handles dotted paths, several
operators on one path, and `$and`/`$or`/`$nor` groups.

## Extends

- [`AdapterCore`](../wiki/index.Interface.AdapterCore)\<`TFilter`\>

## Type Parameters

### TFilter

`TFilter`

The filter type this dialect produces.

## Properties

### rule?

```ts
optional rule?: undefined;
```

Defined in: [packages/graphql-casl/src/conditions.ts:103](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/conditions.ts#L103)

## Methods

### and()

```ts
and(filters): TFilter;
```

Defined in: [packages/graphql-casl/src/conditions.ts:65](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/conditions.ts#L65)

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

Defined in: [packages/graphql-casl/src/conditions.ts:69](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/conditions.ts#L69)

The filter that matches every row.

#### Returns

`TFilter`

#### Inherited from

[`AdapterCore`](../wiki/index.Interface.AdapterCore).[`everything`](../wiki/index.Interface.AdapterCore#everything)

***

### leaf()

```ts
leaf(condition): TFilter;
```

Defined in: [packages/graphql-casl/src/conditions.ts:100](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/conditions.ts#L100)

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

Defined in: [packages/graphql-casl/src/conditions.ts:102](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/conditions.ts#L102)

Negation, for `cannot` rules and for `$nor`.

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

Defined in: [packages/graphql-casl/src/conditions.ts:71](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/conditions.ts#L71)

The filter that matches no row. Only argument scoping's `onDenyAll: 'nothing'` needs it.

#### Returns

`TFilter`

#### Inherited from

[`AdapterCore`](../wiki/index.Interface.AdapterCore).[`nothing`](../wiki/index.Interface.AdapterCore#nothing)

***

### or()

```ts
or(filters): TFilter;
```

Defined in: [packages/graphql-casl/src/conditions.ts:67](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/conditions.ts#L67)

Any of these may hold.

#### Parameters

##### filters

`TFilter`[]

#### Returns

`TFilter`

#### Inherited from

[`AdapterCore`](../wiki/index.Interface.AdapterCore).[`or`](../wiki/index.Interface.AdapterCore#or)
