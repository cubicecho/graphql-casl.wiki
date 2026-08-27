# Interface: CheckableRule()

Defined in: [packages/graphql-casl/src/rules.ts:72](https://github.com/cubicecho/graphql-casl/blob/27e2d9187e122d9b1b9349051c45e89f3650b994/packages/graphql-casl/src/rules.ts#L72)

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

Defined in: [packages/graphql-casl/src/rules.ts:72](https://github.com/cubicecho/graphql-casl/blob/27e2d9187e122d9b1b9349051c45e89f3650b994/packages/graphql-casl/src/rules.ts#L72)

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

Defined in: [packages/graphql-casl/src/rules.ts:74](https://github.com/cubicecho/graphql-casl/blob/27e2d9187e122d9b1b9349051c45e89f3650b994/packages/graphql-casl/src/rules.ts#L74)

The decision, callable without running the resolver.

***

### ruleName

```ts
readonly ruleName: string;
```

Defined in: [packages/graphql-casl/src/rules.ts:76](https://github.com/cubicecho/graphql-casl/blob/27e2d9187e122d9b1b9349051c45e89f3650b994/packages/graphql-casl/src/rules.ts#L76)

A label used in combinator error messages. May be empty.
