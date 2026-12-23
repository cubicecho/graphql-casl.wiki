# Interface: SkeletonAdapter\<TFilter\>

Defined in: [packages/graphql-casl/src/conditions.ts:83](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/conditions.ts#L83)

A dialect that controls the boolean operators and passes conditions through verbatim.

## Remarks

A rule using `$in` still yields `$in` in the result. Use a [LeafAdapter](../wiki/index.Interface.LeafAdapter) when the target dialect
spells its comparisons differently.

## Extends

- [`AdapterCore`](../wiki/index.Interface.AdapterCore)\<`TFilter`\>

## Type Parameters

### TFilter

`TFilter`

The filter type this dialect produces.

## Properties

### leaf?

```ts
optional leaf?: undefined;
```

Defined in: [packages/graphql-casl/src/conditions.ts:86](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/conditions.ts#L86)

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

***

### rule()

```ts
rule(conditions, inverted): TFilter;
```

Defined in: [packages/graphql-casl/src/conditions.ts:85](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/conditions.ts#L85)

One rule's conditions as a filter. An `inverted` rule (`cannot`) must come back **negated**.

#### Parameters

##### conditions

`object`

##### inverted

`boolean`

#### Returns

`TFilter`
