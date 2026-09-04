# Interface: CheckableRule()

Defined in: [packages/graphql-casl/src/rules.ts:83](https://github.com/cubicecho/graphql-casl/blob/eff66202c6c35f55140c7d5a92246029907d9437/packages/graphql-casl/src/rules.ts#L83)

A [Rule](../wiki/index.TypeAlias.Rule) that also exposes its decision as a standalone [Check](../wiki/index.TypeAlias.Check).

A plain `Rule` denies by *throwing*, and the only way to ask it for a verdict
is to run it — which lets it call the resolver. A `CheckableRule` can be asked
without that side effect, so it can be an operand of `and` / `or` / `not` /
`chain` / `race`.

Both forms remain valid map entries. Rules built by [rule](../wiki/index.Function.rule), by
`createCan`, and the [accept](../wiki/index.Variable.accept) / [deny](../wiki/index.Variable.deny) primitives are checkable;
hand-written middleware and `createCan(...).onResult` rules are not, because
they need the resolver to reach their decision.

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

Defined in: [packages/graphql-casl/src/rules.ts:83](https://github.com/cubicecho/graphql-casl/blob/eff66202c6c35f55140c7d5a92246029907d9437/packages/graphql-casl/src/rules.ts#L83)

A [Rule](../wiki/index.TypeAlias.Rule) that also exposes its decision as a standalone [Check](../wiki/index.TypeAlias.Check).

A plain `Rule` denies by *throwing*, and the only way to ask it for a verdict
is to run it — which lets it call the resolver. A `CheckableRule` can be asked
without that side effect, so it can be an operand of `and` / `or` / `not` /
`chain` / `race`.

Both forms remain valid map entries. Rules built by [rule](../wiki/index.Function.rule), by
`createCan`, and the [accept](../wiki/index.Variable.accept) / [deny](../wiki/index.Variable.deny) primitives are checkable;
hand-written middleware and `createCan(...).onResult` rules are not, because
they need the resolver to reach their decision.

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

## Properties

### check

```ts
readonly check: Check;
```

Defined in: [packages/graphql-casl/src/rules.ts:85](https://github.com/cubicecho/graphql-casl/blob/eff66202c6c35f55140c7d5a92246029907d9437/packages/graphql-casl/src/rules.ts#L85)

The decision, callable without running the resolver.

***

### ruleName

```ts
readonly ruleName: string;
```

Defined in: [packages/graphql-casl/src/rules.ts:87](https://github.com/cubicecho/graphql-casl/blob/eff66202c6c35f55140c7d5a92246029907d9437/packages/graphql-casl/src/rules.ts#L87)

A label used in combinator error messages. May be empty.
