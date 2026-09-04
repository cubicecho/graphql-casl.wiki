# Function: and()

```ts
function and(...rules): CheckableRule;
```

Defined in: [packages/graphql-casl/src/combinators.ts:143](https://github.com/cubicecho/graphql-casl/blob/efca9980b496e9517fb92bc53971c9eddec2eb5b/packages/graphql-casl/src/combinators.ts#L143)

Passes when **every** operand passes. Operands are evaluated **in parallel**;
on failure the **first** failing operand's error is thrown.

Use [chain](../wiki/index.Function.chain) when the operands must run in order, or when a later one is
expensive and should be skipped once an earlier one has already failed.

## Parameters

### rules

...[`Rule`](../wiki/index.TypeAlias.Rule)[]

## Returns

[`CheckableRule`](../wiki/index.Interface.CheckableRule)

## Example

```ts
Mutation: { publish: and(isAuthor, isNotBanned) }
```
