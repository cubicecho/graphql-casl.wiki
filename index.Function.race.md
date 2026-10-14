# Function: race()

```ts
function race(...rules): CheckableRule;
```

Defined in: [packages/graphql-casl/src/combinators.ts:323](https://github.com/cubicecho/graphql-casl/blob/a6216e1842c40c2642bf4f5a20cdbeb46aa8655e/packages/graphql-casl/src/combinators.ts#L323)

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
