# Function: or()

```ts
function or(...rules): CheckableRule;
```

Defined in: [packages/graphql-casl/src/combinators.ts:92](https://github.com/cubicecho/graphql-casl/blob/f70ceaeee4aa6dc031316504888e797fba8bb2fc/packages/graphql-casl/src/combinators.ts#L92)

Passes when **any** operand passes. Operands are evaluated **in parallel**;
when all of them fail the **last** operand's error is thrown, on the reasoning
that the last branch is the most specific fallback and so the most useful
thing to tell the caller.

Use [race](../wiki/index.Function.race) to stop at the first operand that passes instead of always
evaluating all of them.

## Parameters

### rules

...[`Rule`](../wiki/index.TypeAlias.Rule)[]

## Returns

[`CheckableRule`](../wiki/index.Interface.CheckableRule)

## Example

```ts
Query: { invoice: or(isOwner, isAccountant) }
```
