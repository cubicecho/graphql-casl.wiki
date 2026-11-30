# Interface: CheckableRule()

Defined in: [packages/graphql-casl/src/rules.ts:88](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/rules.ts#L88)

A [Rule](../wiki/index.TypeAlias.Rule) that also exposes its decision as a standalone [Check](../wiki/index.TypeAlias.Check).

## Remarks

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

Defined in: [packages/graphql-casl/src/rules.ts:88](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/rules.ts#L88)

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

A plain `Rule` denies by *throwing*, and the only way to ask it for a verdict
is to run it — which lets it call the resolver. A `CheckableRule` can be asked
without that side effect, so it can be an operand of `and` / `or` / `not` /
`chain` / `race`.

Both forms remain valid map entries. Rules built by [rule](../wiki/index.Function.rule), by
`createCan`, and the [accept](../wiki/index.Variable.accept) / [deny](../wiki/index.Variable.deny) primitives are checkable;
hand-written middleware and `createCan(...).onResult` rules are not, because
they need the resolver to reach their decision.

## Properties

### check

```ts
readonly check: Check;
```

Defined in: [packages/graphql-casl/src/rules.ts:90](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/rules.ts#L90)

The decision, callable without running the resolver.

***

### ruleName

```ts
readonly ruleName: string;
```

Defined in: [packages/graphql-casl/src/rules.ts:92](https://github.com/cubicecho/graphql-casl/blob/20c235410c326cc3fc5824539e4d743630e841ea/packages/graphql-casl/src/rules.ts#L92)

A label used in combinator error messages. May be empty.
