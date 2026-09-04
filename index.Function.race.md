# Function: race()

```ts
function race(...rules): CheckableRule;
```

Defined in: [packages/graphql-casl/src/combinators.ts:249](https://github.com/cubicecho/graphql-casl/blob/62fcb3236f2b2f0821ba46839b9eb29f75694021/packages/graphql-casl/src/combinators.ts#L249)

Sequential [or](../wiki/index.Function.or): evaluates operands in order and stops at the first one
that passes. When all of them fail, the last operand's error is thrown.

Put the cheap or common case first — a passing first operand means the rest
never run.

Like [or](../wiki/index.Function.or), an operand that **throws** counts as a failed operand and the
next one still runs; the error is rethrown only if no operand passes.

## Parameters

### rules

...[`Rule`](../wiki/index.TypeAlias.Rule)[]

## Returns

[`CheckableRule`](../wiki/index.Interface.CheckableRule)

## Example

```ts
Query: { report: race(isCachedAsAllowed, askOpenFga) }
```
