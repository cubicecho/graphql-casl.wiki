# Function: race()

```ts
function race(...rules): CheckableRule;
```

Defined in: [packages/graphql-casl/src/combinators.ts:144](https://github.com/cubicecho/graphql-casl/blob/1b0e9fc68748305667a8151ab347d30f737eae72/packages/graphql-casl/src/combinators.ts#L144)

Sequential [or](../wiki/index.Function.or): evaluates operands in order and stops at the first one
that passes. When all of them fail, the last operand's error is thrown.

Put the cheap or common case first — a passing first operand means the rest
never run.

## Parameters

### rules

...[`Rule`](../wiki/index.TypeAlias.Rule)[]

## Returns

[`CheckableRule`](../wiki/index.Interface.CheckableRule)

## Example

```ts
Query: { report: race(isCachedAsAllowed, askOpenFga) }
```
