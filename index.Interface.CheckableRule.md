# Interface: CheckableRule()

Defined in: [packages/graphql-casl/src/rules.ts:62](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/rules.ts#L62)

A [Rule](../wiki/index.TypeAlias.Rule) that also exposes its decision as a standalone [Check](../wiki/index.TypeAlias.Check).

## Remarks

It can be asked for a verdict without running the resolver, so it can be an operand of `and`, `or`,
`not`, `chain` and `race`. [rule](../wiki/index.Function.rule), `createCan(...)`, [accept](../wiki/index.Variable.accept) and [deny](../wiki/index.Variable.deny) are checkable.
Hand-written middleware and `createCan(...).onResult` are not.

## Extends

- [`Rule`](../wiki/index.TypeAlias.Rule)

```ts
CheckableRule(
   resolve, 
   parent, 
   args, 
   context, 
info): Promise<any>;
```

Defined in: [packages/graphql-casl/src/rules.ts:62](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/rules.ts#L62)

A [Rule](../wiki/index.TypeAlias.Rule) that also exposes its decision as a standalone [Check](../wiki/index.TypeAlias.Check).

## Parameters

### resolve

`ResolveFn`

### parent

`unknown`

### args

`unknown`

### context

`any`

### info

`GraphQLResolveInfo`

## Returns

`Promise`\<`any`\>

## Remarks

It can be asked for a verdict without running the resolver, so it can be an operand of `and`, `or`,
`not`, `chain` and `race`. [rule](../wiki/index.Function.rule), `createCan(...)`, [accept](../wiki/index.Variable.accept) and [deny](../wiki/index.Variable.deny) are checkable.
Hand-written middleware and `createCan(...).onResult` are not.

## Properties

### check

```ts
readonly check: Check;
```

Defined in: [packages/graphql-casl/src/rules.ts:64](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/rules.ts#L64)

The decision, callable without running the resolver.

***

### ruleName

```ts
readonly ruleName: string;
```

Defined in: [packages/graphql-casl/src/rules.ts:66](https://github.com/cubicecho/graphql-casl/blob/0b5c39b0031941a01a08719955520ab85cae2945/packages/graphql-casl/src/rules.ts#L66)

A label used in combinator error messages. May be empty.
