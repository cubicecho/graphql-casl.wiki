# Function: race()

```ts
function race(...rules): CheckableRule;
```

Defined in: [packages/graphql-casl/src/combinators.ts:323](https://github.com/cubicecho/graphql-casl/blob/04ac36159db98db641cbb4b212c79bf5b809e961/packages/graphql-casl/src/combinators.ts#L323)

Sequential [or](../wiki/index.Function.or): evaluates operands in order and stops at the first one
that passes.

## Parameters

### rules

...[`Rule`](../wiki/index.TypeAlias.Rule)[]

The operands, in evaluation order.

## Returns

[`CheckableRule`](../wiki/index.Interface.CheckableRule)

A checkable rule.

## Remarks

When all of them fail, the last operand's error is thrown.

Put the cheap or common case first — a passing first operand means the rest
never run.

Like [or](../wiki/index.Function.or), an operand that **throws** counts as a failed operand and the
next one still runs; the error is rethrown only if no operand passes.

## Example

```ts
Query: { report: race(isCachedAsAllowed, askOpenFga) }
```
