# Function: or()

```ts
function or(...rules): CheckableRule;
```

Defined in: [packages/graphql-casl/src/combinators.ts:213](https://github.com/cubicecho/graphql-casl/blob/afe6bde3435ccc8f52a7627c27e2f5aae0a6ffa5/packages/graphql-casl/src/combinators.ts#L213)

Passes when **any** operand passes.

## Parameters

### rules

...[`Rule`](../wiki/index.TypeAlias.Rule)[]

The operands; each must be checkable.

## Returns

[`CheckableRule`](../wiki/index.Interface.CheckableRule)

A checkable rule.

## Throws

If there are no operands, or one is not checkable.

## Remarks

Operands are evaluated **in parallel**, and when all of them fail the **last** operand's error is
thrown. One that **throws** counts as failed, so another can still carry the field; if none passes,
that error is rethrown unchanged. Use [race](../wiki/index.Function.race) to stop at the first operand that passes.

## Example

```ts
Query: { invoice: or(isOwner, isAccountant) }
```
