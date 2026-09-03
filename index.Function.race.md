# Function: race()

```ts
function race(...rules): CheckableRule;
```

Defined in: [packages/graphql-casl/src/combinators.ts:200](https://github.com/cubicecho/graphql-casl/blob/efd55fbff7d7bbfc2f39708c54a4b8b6ff132aa2/packages/graphql-casl/src/combinators.ts#L200)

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
